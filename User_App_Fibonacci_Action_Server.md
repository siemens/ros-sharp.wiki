# Fibonacci Action Server

Note: This tutorial assumes that you have completed:

- [Installation and Configuration](User_Inst_InstallationAndConfiguration)
- Writing a Simple Action Client ([Humble](https://docs.ros.org/en/humble/Tutorials/Intermediate/Writing-an-Action-Server-Client/Py.html)) ([Noetic](http://wiki.ros.org/actionlib_tutorials/Tutorials/SimpleActionClient))
- [How to add new Message Types](https://github.com/siemens/ros-sharp/wiki/Dev_NewMessageTypes)

### Table of Contents
1. Configure Action Server on Unity
2. Run the Action Client on ROS
3. About the Server State Machine Model
4. The Code Explained

<details>
<summary class="button primary"><u><b>ROS2 Humble</b></u></summary>

</details>

<details>
<summary class="button primary"><u><b>ROS1 Noetic</b></u></summary>

## 1. Configure Action Server on Unity
* Create a new empty `GameObject`, name it as 'RosConnector'. This is where we will attach our `RosConnector` and `UnityFibonacciActionServer` components.

* `Action Name` is the name of the action, set it to "fibonacci". Usually published and subscribed topics are named as 'action_name/goal', 'action_name/feedback', etc.

* `Status` and `Feedback` are the fields to inform users about the current state of action server, and updated by `FibonacciActionServer` object in accordance with the server state machine model.

* Simply run the Unity3D application, and then run the action client on the ROS side.

![User_App_ROS_UnityActionClient_Inspector](img/User_App_ROS_UnityActionServer_Inspector.PNG)


## 2. Run the Action Client on ROS
* *Note: This section assumes that you have ROS installed on a machine accessible from Unity machine and have `rosbridge_server` installed in ROS. See [our wiki page](https://github.com/siemens/ros-sharp/wiki/User_Inst_ROSOnUbuntu) for installation guide*

* In order to get Unity to talk to ROS, fire up `RosBridge WebSocket` by running the following in terminal

```sh
$ roslaunch rosbridge_server rosbridge_websocket.launch
```
* Then get Fibonacci client from ROS tutorial ["Writing a Simple Action Client"](http://wiki.ros.org/actionlib_tutorials/Tutorials/SimpleActionClient) running by executing the following in a separate terminal window:

```sh
$ rosrun actionlib_tutorials fibonacci_client
```

![User_App_Actionlib_RosClient](img/User_App_Actionlib_RosClient.PNG)

* You should now see on Unity3D inspector window that status and feedback fields are being updated. Once the goal has succeeded, check back in your ROS machine and see that the client has received a result.

![User_App_Actionlib_RosClientSuccess](img/User_App_Actionlib_RosClientSuccess.PNG)


## 3. About the Server State Machine Model
* In [Actionlib Detailed Description](http://wiki.ros.org/actionlib/DetailedDescription), ROS defines the action server with the following state machine model:

![Original at: http://wiki.ros.org/actionlib/DetailedDescription?action=AttachFile&do=get&target=server_states_detailed.png](img/Dev_Action_State_Machine.png)

*Image from [ROS Actionlib Detailed Description](http://wiki.ros.org/actionlib/DetailedDescription)*

* [`ActionServer.cs`](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/Actionlib/ActionServer.cs) implements the state machine model above. (See [Action Server State Machine Model](Dev_Action_Server_State_Machine_Model) for details). For this example, we will only implement the following simplified state machine:

![User_App_UnityServer_StateMachine](img/User_App_UnityServer_StateMachine.PNG)


| **Transition**     | **Representing Method**                | **On transition method**                                |
|:-------------------|:---------------------------------------|:--------------------------------------------------------|
| **Receive Goal**   | `private void GoalCallback(actionGoal)`| `protected abstract void OnGoalReceived()`              |
| **Cancel Request** | `private void CancelCallback(goalID)`  | `protected abstract void OnGoalPreempting()`            |
| **setAccepted**    | `protected void SetAccepted()`         | `protected abstract void OnGoalActive()`                |
| **setRejected**    | `protected void SetRejected()`         | `protected virtual void OnGoalRejected()`               |
| **setSucceeded**   | `protected void SetSucceeded()`        | `protected virtual void OnGoalSucceeded()`              |
| **setCanceled**    | `protected void SetCanceled()`         | `protected virtual void OnGoalCanceled()`               |


## 4. The Code Explained
* [`ActionServer.cs`](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/Actionlib/ActionServer.cs) is an abstract class which can be implemented by providing the message types of the defined ROS action. Please see the example implementation [`FibonacciActionServer.cs`](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/Actionlib/FibonacciActionServer.cs) to observe the message types used for Fibonacci action example.

```csharp
public abstract class ActionServer<TAction, TActionGoal, TActionResult, TActionFeedback, TGoal, TResult, TFeedback>
    where TAction : Action<TActionGoal, TActionResult, TActionFeedback, TGoal, TResult, TFeedback>
    where TActionGoal : ActionGoal<TGoal>
    where TActionResult : ActionResult<TResult>
    where TActionFeedback : ActionFeedback<TFeedback>
    where TGoal : Message
    where TResult : Message
    where TFeedback : Message
    {
        public string status = "";
        public string feedback = "";

        private ManualResetEvent isProcessingGoal = new ManualResetEvent(false);
        private Thread goalHandler;
```
* [`ManualResetEvent`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.manualresetevent?view=netframework-4.8) `isProcessingGoal` is used to notify goal processing thread to stop processing the goal.

* [`Thread`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.thread?view=netframework-4.8) `goalHandler` is the asynchronous goal handling thread. Goal handling is executed on a separate thread to allow for goal preempting.

* `ActionServer` has generic callback functions for subscriptions to 'action_name/goal' and 'action_name/cancel', in which application-specific state transition functions are called.

* In order to implement `ActionServer`, users only have to implement these state transition functions, for example, *OnGoalReceived()* function to process the goal request from the action client.

```csharp
// When receive a new goal
protected abstract void OnGoalReceived();
private void GoalCallback(TActionGoal actionGoal)
{
    action.action_goal = actionGoal;
    UpdateAndPublishStatus(ActionStatus.PENDING);
    OnGoalReceived();
}
```

* `FibonacciActionServer` object can be instantiated either on Unity3D or in a console application.

* For the use of action server implementation on Unity3D, please see [`UnityFibonacciActionServer.cs`](https://github.com/siemens/ros-sharp/blob/master/Unity3D/Assets/RosSharp/Scripts/RosBridgeClient/RosCommuncation/UnityFibonacciActionSever.cs).

```csharp
public class UnityFibonacciActionSever : MonoBehaviour
{
    private RosConnector rosConnector;
    private FibonacciActionServer fibonacciActionServer;

    public string actionName;
    public string status;
    public string feedback;

    private void Start()
    {
        rosConnector = GetComponent<RosConnector>();
        fibonacciActionServer = new FibonacciActionServer(actionName, rosConnector.RosSocket, new Log(x => Debug.Log(x)));
        fibonacciActionServer.Initialize();
    }
```

* Note that this is a MonoBehaviour class. On Unity3D application start, `FibonacciActionServer` object is instantiated with an action name, a RosSocket, and a [Log](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/Log.cs) delegate.

```csharp
private void Update()
{
    fibonacciActionServer.PublishStatus();
    status = fibonacciActionServer.GetStatus().ToString();
    feedback = fibonacciActionServer.GetFeedbackSequenceString();
}
```

* On every Unity3D update step, we publish the status of the server to ROS and call some getter functions of the server instance to update the fields on the inspector.

* For the use of action server implementation in a console application, please see [`FibonacciActionServerConsoleExample.cs`](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClientTest/FibonacciActionServerConsoleExample.cs).


</details>
<br>

**Next tutorial: [Unity application examples without ROS communication](User_App_NoROS_ApplicationExamplesWithoutROSConnection)**

----
© Siemens AG, 2017-2025
