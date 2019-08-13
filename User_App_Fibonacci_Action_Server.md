# Fibonacci Action Server

## 0. This tutorial assumes that you have completed:

- [1 - Installation and Configuration](User_Inst_InstallationAndConfiguration).
- [Writing a Simple Action Client](http://wiki.ros.org/actionlib_tutorials/Tutorials/SimpleActionClient)
- [How to add new Message Types](https://github.com/siemens/ros-sharp/wiki/Dev_NewMessageTypes)

## 1. Creating a simple server
### 1.1 Initialization

Create a new empty `GameObject`. This is where we will attach our fibonacci server script.

![User_App_UnityServer_GameObject](img/User_App_UnityServer_GameObject.PNG)

And we shall call it with a very unoriginal name `FibonacciServer`.

![User_App_UnityServer_Name](img/User_App_UnityServer_Name.PNG)

#### 1.2.0 Server State Model

In [Actionlib Detailed Description](http://wiki.ros.org/actionlib/DetailedDescription) ROS defined the action server with a state machine model:

![Original at: http://wiki.ros.org/actionlib/DetailedDescription?action=AttachFile&do=get&target=server_states_detailed.png](img/Dev_Action_State_Machine.png)

*Image from [ROS Actionlib Detailed Description](http://wiki.ros.org/actionlib/DetailedDescription)*

Our [`ActionServer`](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/Actionlib/ActionServer.cs) implements the state machine model above. (See [Action Server State Machine Model](Action-Server-State-Machine-Model) for details)

For this example, we will only implement the following simplified state machine:

![User_App_UnityServer_StateMachine](img/User_App_UnityServer_StateMachine.PNG)


| **Transition**     | **Representing Method**                | **On transition method**                                |
|:-------------------|:---------------------------------------|:--------------------------------------------------------|
| **Receive Goal**   | `private void GoalCallback(actionGoal)`| `protected abstract void OnGoalReceived()`              |
| **Cancel Request** | `private void CancelCallback(goalID)`  | `protected abstract void OnGoalPreempting()`            |
| **setAccepted**    | `protected void SetAccepted()`         | `protected abstract void OnGoalActive()`                |
| **setRejected**    | `protected void SetRejected()`         | `protected virtual void OnGoalRejected()`               |
| **setSucceeded**   | `protected void SetSucceeded()`        | `protected virtual void OnGoalSucceeded()`              |
| **setCanceled**    | `protected void SetCanceled()`         | `protected virtual void OnGoalCanceled()`               | 

#### 1.2.1 The code

Please take a look at the code at `Assets/RosSharp/Scripts/RosBridgeClient/ActionHandling/FibonacciActionServerComponent.cs`

Original can be found [in our repository](https://github.com/siemens/ros-sharp/blob/master/Unity3D/Assets/RosSharp/Scripts/RosBridgeClient/ActionHandling/FibonacciActionServerComponent.cs) 

#### 1.2.2 The code explained

```csharp
using System;
using System.Threading;
using System.Collections.Generic;

using UnityEngine;

using RosSharp.RosBridgeClient.Actionlib;
using RosSharp.RosBridgeClient.Protocols;
using RosSharp.RosBridgeClient.MessageTypes.ActionlibTutorials;
using RosSharp.RosBridgeClient.MessageTypes.Actionlib;
```

- `System` gives you `String` for string manipulations and `Guid` for generating Goal ID
- `System.Threading` gives you multithreading support so goal processing can be run on a separate, cancel-able thread.
- `System.Collections.Generics` provides `List<>`
- `UnityEngine` gives you access to Unity functions
- `RosSharp.RosBridgeClient.Actionlib` is the action library used forimplementing simple action clients
- `RosSharp.RosBridgeClient.Protocols` is used for `WebSockets` connection to ROS
- `RosSharp.RosBridgeClient.MessageTypes.ActionlibTutorials` is where the C# classes for `Fibonacci.action` lives
- `RosSharp.RosBridgeClient.MessageTypes.Actionlib` is where the C# classes for actionlib messages, such as `GoalStatus` lives.

```csharp
namespace RosSharp.RosBridgeClient
{
    public class FibonacciActionServerComponent : MonoBehaviour
    {
```

Here we will enclose our classes in the `RosBridgeClient` namespace and we will have a class that extends [`MonoBehaviour`](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html) to be executed by Unity.

```csharp
        public string actionName = "fibonacci";
        public Protocol protocol = Protocol.WebSocketSharp;
        public string serverURL = "ws://192.168.137.195:9090";
        public RosSocket.SerializerEnum serializer = RosSocket.SerializerEnum.JSON;
        public int timeout = 10;
        public float timeStep = 0.2f;
```

- `actionName`: provides `rostopic` name in order to communicate with ROS
- `protocol`: for this example, we will use `WebSocketSharp`. The other option is `WebSocketNET`
- `serverURL`: address for the action server. Starts with `ws://` which stands for `WebSocket`, followed by ROS host machine IP and the port which RosBridge is communicating through
- `serializer`: for this example, we will use `JSON`. The other option is `BSON`
- `timeout` time in seconds to wait for communication with ROS. Not used in this example
- `timestep` time interval in seconds for each run loop in client, which is responsible for checking action status, loop intervals, etc.

```csharp
        private FibonacciActionServer server;
```

An instance of our fibonacci server class (we will cover that soon)

```csharp
        public string status = "";
        public string feedback = "";
```
We will use those public variables to show action status in inspector

```csharp
        private void Awake()
        {
            server = new FibonacciActionServer(new FibonacciAction(), actionName, protocol, serverURL, serializer, timeout, timeStep);
        }
```
When an instance of our extension to `MonoBehaviour` is created ([Awake](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Awake.html)), we will create an instance of `FibonacciActionServer` (implemented later in the tutorial), and pass in a `FibonacciServer` instance with its `action_goal` set with our requested fibonacci order.

```csharp
        // Start is called before the first frame update
        private void Start()
        {
            server.Start();
        }
```
Before the first frame update when we enter play mode ([Start](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Start.html)), start the server

```csharp
       // Update is called once per frame
        private void Update()
        {
            server.UpdateStatus();
            status = server.GetStatusString();
            feedback = server.GetFeedbackSequenceString();
        }
```
For each frame ([Update](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Update.html)]), we will ask the server publish its status, which is how a ROS `SimpleActionClient` determines if the server is up. We will also update our displayed action status from server instance.

```csharp
        private void OnDestroy()
        {
            server.Stop();
        }
    }
``` 
When Unity exits play mode ([OnDestroy](https://docs.unity3d.com/2017.1/Documentation/ScriptReference/MonoBehaviour.OnDestroy.html)) we will stop the server

```csharp
    public class FibonacciActionServer : ActionServer<FibonacciAction, FibonacciActionGoal, FibonacciActionResult, FibonacciActionFeedback, FibonacciGoal, FibonacciResult, FibonacciFeedback>
    {
        private ManualResetEvent isProcessingGoal = new ManualResetEvent(false);

        private Thread goalHandler;

        public FibonacciActionServer(FibonacciAction action, string actionName, Protocol protocol, string serverURL, RosSocket.SerializerEnum serializer, int timeout, float timeStep) : base(action, actionName, protocol, serverURL, serializer, timeout, timeStep) { }
```
Now, onto the `FibonacciActionServer` where all the *action* takes place

`FibonacciActionServer` will extend `RosSharp.RosBridgeServer.Actionlib.ActionServer` and we will provide generic arguments `<FibonacciAction, FibonacciActionGoal, FibonacciActionResult, FibonacciActionFeedback, FibonacciGoal, FibonacciResult, FibonacciFeedback>` which corresponds to generated classes from `Fibonacci.action` to ensure type safety (aka not using random message classes and cause bad things to happen).

[`ManualResetEvent`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.manualresetevent?view=netframework-4.8) `isProcessingGoal` is used to notify goal processing thread to stop processing the goal

[`Thread`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.thread?view=netframework-4.8) `goalHandler` is the asynchronous goal handling thread. Goal handling is executed on a separate thread to allow for goal preempting.

*Optionally, goal processing can be carried out in the main thread if the goal is not allowed to be preempted*

```charp
        protected bool IsGoalValid()
        {
            return action.action_goal.goal.order >= 1;
        }
```
For this example, any fibonacci order less than 1 is invalid. Goal validity will be checked when we receive the goal and will reject the goal if it's invalid.

```csharp
        private void ExecuteFibonacciGoal()
        {
            isProcessingGoal.Set();
```
This is where the fibonacci sequence will be computed. To keep the thread running we will set `isProcessingGoal`

```csharp
           List<int> sequence = new List<int> { 0, 1 };

            action.action_feedback.feedback.sequence = sequence.ToArray();
            PublishFeedback();
```
Initialize fibonacci base cases and publish that as feedback

```csharp
            for (int i = 1; i < action.action_goal.goal.order; i++)
            {
                if (!isProcessingGoal.WaitOne(0))
                {
                    action.action_result.result.sequence = sequence.ToArray();
                    SetCanceled();
                    return;
                }

                sequence.Add(sequence[i] + sequence[i - 1]);
                action.action_feedback.feedback.sequence = sequence.ToArray();
                PublishFeedback();

                Thread.Sleep(millisecondsTimestep);
            }
```
The for loop computes fibonacci sequence up to requested order. The if statement will be executed when `isProcessingGoal` is set to false, which happens when the goal is canceled. When the goal is canceled, we will return the current sequence as result.

For each loop cycle, we will send the current sequence as feedback and sleep for the timestep duration so server have some time to process the feedback we sent.

```csharp
            action.action_result.result.sequence = sequence.ToArray();
            SetSucceeded();
```
When we are done, update action result and we have succeeded. *Yay!*

```csharp
        public void UpdateStatus()
        {
            PublishStatus();
        }
```
Those methods allow our Unity `MonoBehaviour` class `FibonacciActionServerComponent` to ask the server to publish its current status.

```csharp
        public string GetStatusString()
        {
            return GetStatus().ToString();
        }

        public string GetFeedbackSequenceString()
        {
            return String.Join(",", action.action_feedback.feedback.sequence);
        }
```
Those methods allow our Unity `MonoBehaviour` class `FibonacciActionServerComponent` to get status and feedback string from client and display those in inspector.

```csharp
        protected override void OnGoalReceived()
        {
            if (IsGoalValid())
            {
                SetAccepted("Fibonacci Action Server: The goal has been accepted");
            }
            else
            {
                SetRejected("Fibonacci Action Server: Cannot generate fibonacci sequence of order less than 1");
            }
        }
```
When we receive a goal, we will determine if the goal is valid, then accept or reject the goal. The string parameter passes on a message that will be published in feedback

```csharp
        protected override void OnGoalRecalling(GoalID goalID)
        {
            // Left blank for this example
        }
```
Since we will be on `PENDING` for a very brief amount of time (namely the `OnGoalReceived()` code block), we will not do anything `OnGoalRecalling`. 

```csharp
        protected override void OnGoalRejected()
        {
            LogWarning("Cannot generate fibonacci sequence of order less than 1. Goal Rejected");
        }
```
For `OnGoalRejected` we will log a warning for why the goal is rejected

```csharp
        protected override void OnGoalActive()
        {
            goalHandler = new Thread(ExecuteFibonacciGoal);
            goalHandler.Start();
        }
```
When the goal is accepted and status is set to `ACTIVE`, we will start a new [`Thread`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.thread?view=netframework-4.8) for `ExecuteFibonacciGoal()`

```csharp
        protected override void OnGoalPreempting()
        {
            isProcessingGoal.Reset();
            goalHandler.Join();
        }
```
When we receive a cancel goal request when processing the goal, we will set `isProcessingGoal` to false which will cause `ExecuteFibonacciGoal()` to exit for loop and return.

```csharp
        protected override void OnGoalSucceeded()
        {
            isProcessingGoal.Reset();
            Thread.Sleep(millisecondsTimestep);
            UpdateAndPublishStatus(ActionStatus.NO_GOAL);
        }
```
When we succeeded with the goal, we will reset `isProcessingGoal`, wait for a short while (`millisecondsTimestep`) and update server status to be `NO_GOAL` which signals the server to publish an empty status array.

```csharp
        protected override void OnGoalAborted()
        {
            // Left blank for this example
        }
```
Since we will never abort a goal, this is left blank.

```csharp
        protected override void OnGoalCanceled()
        {
            PublishResult();
        }
```
After the goal is canceled, we will publish our intermediate result.

```csharp
       protected override void Log(string log)
        {
            Debug.Log("Fibonacci Action Server: " + log);
        }

        protected override void LogWarning(string log)
        {
            Debug.LogWarning("Fibonacci Action Server: " + log);
        }

        protected override void LogError(string log)
        {
            Debug.LogError("Fibonacci Action Server: " + log);
        }
    }
}
```
`ActionServer` base classes uses `abstract` log methods and we implement those here with Unity `Debug` class to be visible in Unity console and log.

## 2. Attach server script to `FibonacciServer` GameObject
Now since we have all the parts ready, attach `FibonacciActionServerComponent` to `FibonacciServer` GameObject by dragging the script from project browser and dropping on `FibonacciServer`. 

Select `FibonacciServer` and check the inspector to see that `FibonacciActionServerComponent` has been attached

![User_App_UnityServer_Inspector](img/User_App_UnityServer_Inspector.PNG)

### 3.1 Fire up ROS Bridge

*Note: This section assumes that you have ROS installed on a machine accessible from Unity machine.

In order to get Unity to talk to ROS, fire up `RosBridgeClient` by running the following in terminal:

```sh
$ roslaunch rosbridge_server rosbridge_websocket.launch
```

Then get fibonacci client from ROS tutorial [Writing a Simple Action Client](http://wiki.ros.org/actionlib_tutorials/Tutorials/SimpleActionClient) running by executing the following in a separate terminal window:

```sh
$ rosrun actionlib_tutorials fibonacci_client
```

![User_App_Actionlib_RosClient](img/User_App_Actionlib_RosClient.PNG)

Then, back in Unity, start play mode and observe `Status` and `Feedback` fields in inspector

![User_App_UnityServer_Inspector_Feedback](img/User_App_UnityServer_Inspector_Feedback.PNG)

Once the goal has succeeded, check back in your ROS machine and see that the client has received a result

![User_App_Actionlib_RosClientSuccess](img/User_App_Actionlib_RosClientSuccess.PNG)

© Siemens AG, 2017-2019 Author: Sifan Ye (sifan.ye@siemens.com)