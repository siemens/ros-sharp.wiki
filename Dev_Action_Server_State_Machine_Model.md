# Action Server State Machine Model

## Introduction

This document provides an overview of the Action Server State Machine Model in both ROS1 and ROS2. It explains the state transitions, corresponding methods, and action statuses used in the implementation of an action server.



<details>
<summary class="button primary"><u><b>ROS2 Humble</b></u></summary>

## Table of Contents

1. [ROS Action Specification](#1-ros-2-action-specification)
2. [Corresponding Methods](#2-corresponding-methods)
3. [Action Status](#3-action-status)
4. [Client Triggered Transitions](#4-client-triggered-transitions)
5. [Server Triggered Transitions](#5-server-triggered-transitions)
6. [Server Methods](#6-server-methods)
7. [Server Lifecycle](#7-server-lifecycle)


### 1. ROS 2 Action Specification

In ROS 2, the action server follows a state machine model similar to ROS 1 but with changes in terminology and implementation. The state transitions are defined by methods and managed via the `ActionStatus` enum.

In [ROS2 action design page](https://design.ros2.org/articles/actions.html), ROS defined the action server with a state machine model:

![ROS2 Action State Machine](img/Dev_Action_State_Machine_ROS2.png)

*Image from [ROS2 Action Design](https://design.ros2.org/articles/actions.html)*

### 2. Corresponding Methods

Our [`ActionServer`](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/Actionlib/ActionServer.cs) implements the state machine model. Each transition in the state machine corresponds to a method, which updates the server's status and invokes user-defined behaviors.

| **Transition**     | **Method**                                | **On transition method**                         |
|:-------------------|:------------------------------------------|:------------------------------------------------|
| **Receive Goal**   | `private void GoalCallback(actionGoal)`   | `protected abstract void OnGoalReceived()`      |
| **Cancel Request** | `private void CancelCallback(goalID)`     | `protected abstract void OnGoalCanceling()`     |
| **Set Accepted**   | `protected void SetAccepted()`            | `protected abstract void OnGoalActive()`        |
| **Set Rejected**   | `protected void SetRejected()`            | `protected virtual void OnGoalRejected()`       |
| **Set Succeeded**  | `protected void SetSucceeded()`           | `protected virtual void OnGoalSucceeded()`      |
| **Set Aborted**    | `protected void SetAborted()`             | `protected virtual void OnGoalAborted()`        |
| **Set Canceled**   | `protected void SetCanceled()`            | `protected virtual void OnGoalCanceled()`       |

### 3. Action Status

The `ActionServer` uses the `ActionStatus` enum, which represents the state of the server. The status can be:

- **`STATUS_NO_GOAL`**: Initial state, no goal received.
- **`STATUS_ACCEPTED`**: Goal is accepted, waiting for processing.
- **`STATUS_EXECUTING`**: Goal is actively being processed.
- **`STATUS_CANCELING`**: Goal is being canceled.
- **`STATUS_SUCCEEDED`**: Goal succeeded.
- **`STATUS_ABORTED`**: Goal was aborted.

### 4. Client Triggered Transitions

**`private void GoalCallback(TActionGoal actionGoal)`**

This method is triggered when the action server receives a new goal. The goal is saved in `action.action_goal`, the server's status is set to `STATUS_ACCEPTED`, and `OnGoalReceived()` is called.

**`protected abstract void OnGoalReceived()`**

This method is implemented by the user to define custom behavior when a new goal is received.

**`private void CancelCallback(string frameId, string action)`**

This method is triggered when a cancel request is received from the client. It changes the server's status to `STATUS_CANCELING` and calls `OnGoalCanceling()`.

**`protected abstract void OnGoalCanceling()`**

This method is implemented by the user to define custom behavior when a goal is being canceled.

### 5. Server Triggered Transitions

**`protected void SetAccepted()`**

This method is used to transition the server status to `STATUS_ACCEPTED` from `STATUS_NO_GOAL`. It then calls `OnGoalActive()`, where the user can start processing the goal.

**`protected abstract void OnGoalActive()`**

This method is invoked when the server status is set to `STATUS_ACCEPTED`. The user can implement this method to start goal processing.

**`protected void SetRejected()`**

This method is used to transition the server status to `STATUS_REJECTED`. It then calls `OnGoalRejected()`.

**`protected virtual void OnGoalRejected()`**

This method is invoked when the goal is rejected, typically used for error handling or logging.

**`protected void SetSucceeded()`**

This method sets the status to `STATUS_SUCCEEDED`, indicating that the goal has been completed successfully. It then calls `OnGoalSucceeded()`.

**`protected virtual void OnGoalSucceeded()`**

This method is invoked when the goal succeeds, and it can be used for result publishing or other completion tasks.

**`protected void SetAborted()`**

This method sets the status to `STATUS_ABORTED`, indicating that the goal was aborted. It then calls `OnGoalAborted()`.

**`protected virtual void OnGoalAborted()`**

This method is invoked when the goal is aborted, and it can be used to handle cleanup or other post-abort tasks.

**`protected void SetCanceled()`**

This method sets the status to `STATUS_CANCELING`, indicating that the goal was canceled. It then calls `OnGoalCanceled()`.

**`protected virtual void OnGoalCanceled()`**

This method is invoked when the goal is canceled. The user can implement custom behavior for goal cancellation.

### 6. Server Methods

**`protected void UpdateAndPublishStatus(ActionStatus actionStatus)`**

This method updates the current action status and publishes it to the appropriate topic. It allows the server to reflect its status changes.

**`protected void PublishFeedback()`**

This method publishes feedback about the goal’s progress.

**`protected void PublishResult()`**

This method publishes the result of the goal processing.

**`protected ActionStatus GetStatus()`**

This method returns the current `ActionStatus` of the server, which can be used for monitoring or debugging.

**`protected virtual void Log(string log)`**

This method allows the user to override logging behavior for different log levels (info, warning, error).

### 7. Server Lifecycle

- **Initialization**: The `Initialize()` method starts the server by advertising the action via the `rosSocket.AdvertiseAction` method.
- **Termination**: The `Terminate()` method stops the server, unadvertises the action, and ensures that the server shuts down cleanly by setting the status to `ABORTED` if the goal was executing or canceling.

---

This revision ensures the terminology is consistent with the provided ROS 2 code structure and reflects the actual states and methods involved in the state transitions for the `ActionServer`.

</details>

<details>
<summary class="button primary"><u><b>ROS1 Noetic</b></u></summary>


## Table of Contents

1. [ROS Action Specification](#1-ros-specification)
2. [Corresponding Methods](#2-corresponding-methods-1)
3. [Action Status](#3-action-status-1)
    3.1. [Client Triggered Transitions](#31-client-triggered-transitions)
    3.2. [Server Triggered Transitions](#32-server-triggered-transitions)
    3.3. [Server Methods](#33-server-methods)
    3.4. [Server Lifecycle](#34-server-life-cycle)

## 1. ROS Specification

In [Actionlib Detailed Description](http://wiki.ros.org/actionlib/DetailedDescription), ROS defined the action server with a state machine model:

![Original at: http://wiki.ros.org/actionlib/DetailedDescription?action=AttachFile&do=get&target=server_states_detailed.png](img/Dev_Action_State_Machine.png)

*Image from [ROS Actionlib Detailed Description](http://wiki.ros.org/actionlib/DetailedDescription)*

Please read the server section of [Actionlib Detailed Description](http://wiki.ros.org/actionlib/DetailedDescription) as our server is based on the ROS state machine model

## 2. Corresponding Methods

Our [`ActionServer`](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/Actionlib/ActionServer.cs) implements the state machine model. Each transition in the state machine is represented by a method. which sets the status of the server and calls methods overridden by you that defines custom behavior after state transition is complete.

| **Transition**     | **Representing Method**                | **On transition method**                                |
|:-------------------|:---------------------------------------|:--------------------------------------------------------|
| **Receive Goal**   | `private void GoalCallback(actionGoal)`| `protected abstract void OnGoalReceived()`              |
| **Cancel Request** | `private void CancelCallback(goalID)`  | `protected abstract void OnGoalRecalling(GoalID goalID)`|
|                    |                                        | `protected abstract void OnGoalPreempting()`            |                                          
| **setAccepted**    | `protected void SetAccepted()`         | `protected abstract void OnGoalActive()`                |
| **setRejected**    | `protected void SetRejected()`         | `protected virtual void OnGoalRejected()`               |
| **setSucceeded**   | `protected void SetSucceeded()`        | `protected virtual void OnGoalSucceeded()`              |
| **setAborted**     | `protected void SetAborted()`          | `protected virtual void OnGoalAborted()`                |
| **setCanceled**    | `protected void SetCanceled()`         | `protected virtual void OnGoalCanceled()`               |

### 3 Action Status

Our [`ActionServer`](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/Actionlib/ActionServer.cs) uses [`ActionStatus`](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/Actionlib/ActionStatus.cs) enum which corresponds to constant byte values in [GoalStatus](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/MessageTypes/Actionlib/msg/GoalStatus.cs)

Additionally, we have an [`ActionStatus`](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/Actionlib/ActionStatus.cs) of `NO_GOAL` which corresponds to server status before receiving a goal.

### 3.1 Client Triggered Transitions

**`private void GoalCallback(TActionGoal actionGoal)`**

This method is called by `WebSocket` subscription for `<action name>/goal` topic. New goal gets stored in `action.action_goal` and server state is set to `PENDING`. Then, `OnGoalReceived()` is called.

**`protected abstract void OnGoalReceived()`**

This method is called by `GoalCallback(actionGoal)` after server saves goal and updates action status. Extension of [`ActionServer`](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/Actionlib/ActionServer.cs) are required to implement this method.

**`private void CancelCallback(GoalID goalID)`**

This method is called by `WebSocket` subscription for `<action name>/cancel` topic, sets action status to `RECALLING` or `PREEMPTING` and calls `OnGoalRecalling(GoalID goalID)` or `OnGoalPreempting()` respectively

**`protected abstract void OnGoalRecalling(GoalID goalID)`**

This method is called by `CancelCallback(goalID)` when a goal is canceled during `PENDING` action state. Extension of [`ActionServer`](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/Actionlib/ActionServer.cs) are required to implement this method.

**`protected abstract void OnGoalPreempting()`**

This method is called by `CancelCallback(goalID)` when a goal is canceled during `ACTIVE` action state. Extension of [`ActionServer`](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/Actionlib/ActionServer.cs) are required to implement this method. Generally used to signal goal processing thread to stop and join.

### 3.2 Server Triggered Transitions

**`protected void SetAccepted(string text = "")`**

This method sets action status to `ACTIVE` from `PENDING` or to `PREEMPTING` from `RECALLING`. Invalid transitions are ignored and logged as a warning. Then `OnGoalActive()` or `OnGoalPreempting()` is called. Optionally, user can pass in a text for extra information in [`GoalStatus`](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/MessageTypes/Actionlib/msg/GoalStatus.cs)

**`protected abstract void OnGoalActive()`**

This method is called by `SetAccepted()` after action status is set to `ACTIVE`. Extension of [`ActionServer`](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/Actionlib/ActionServer.cs) are required to implement this method, and is generally used to start a new thread for goal processing.

**`protected void SetRejected(string text = "")`**

This method sets action status to `REJECTED` from `PENDING` or `RECALLING`. Invalid transitions are ignored and logged as a warning. Then `OnGoalRejected()` is called. Optionally, user can pass in a text for extra information in [`GoalStatus`](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/MessageTypes/Actionlib/msg/GoalStatus.cs)

**`protected virtual void OnGoalRejected() { }`**

This method is called by `SetRejected()` after action status is set to `REJECTED` and doesn't do anything by default.

**`protected void SetSucceeded(TResult result = null, string text = "")`**

This method sets action status to `SUCCEEDED` from `ACTIVE` or `PREEMPTING`. Invalid transitions are ignored and logged as a warning. If user chooses to pass in an optional `Result`, `action.action_result.result` is updated. The result is then published and `OnGoalSucceeded()` is called. Optionally, user can pass in a text for extra information in [`GoalStatus`](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/MessageTypes/Actionlib/msg/GoalStatus.cs)

**`protected virtual void OnGoalSucceeded() { }`**

This method is called by `SetSucceeded()` after action status is set to `SUCCEEDED` and doesn't do anything by default.

**`protected void SetAborted(string text = "")`**

This method sets action status to `ABORTED` from `ACTIVE` or `PREEMPTING`. Invalid transitions are ignored and logged as a warning. Then `OnGoalAborted()` is called. Optionally, user can pass in a text for extra information in [`GoalStatus`](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/MessageTypes/Actionlib/msg/GoalStatus.cs)

**`protected virtual void OnGoalAborted() { }`**

This method is called by `SetAborted()` after action status is set to `ABORTED` and doesn't do anything by default.

**`protected void SetCanceled(TResult result = null, string text = "")`**

This method sets action status to `RECALLED` from `RECALLING` or `PREEMPTED` from `PREEMPTING`. Invalid transitions are ignored and logged as a warning. If user chooses to pass in an optional `Result`, `action.action_result.result` is updated. Then `OnGoalCanceled()` is called. Optionally, user can pass in a text for extra information in [`GoalStatus`](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/MessageTypes/Actionlib/msg/GoalStatus.cs)

**`protected virtual void OnGoalCanceled() { }`**

This method is called by `SetCanceled()` after action status is set to `RECALLED` or `PREEMPTED` and doesn't do anything by default.

### 3.3 Server Methods

**`protected void UpdateAndPublishStatus(ActionStatus actionStatus, string text = "")`**

Updates current action status and calls `PublishStatus()`. Optionally, user can pass in a text for extra information in [`GoalStatus`](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/MessageTypes/Actionlib/msg/GoalStatus.cs). Generally not called in extension classes to prevent illegal state transitions.

**`protected void PublishStatus()`**

Publishes current action status as the first element of a [`GoalStatusArray`](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/MessageTypes/Actionlib/msg/GoalStatusArray.cs) to `<action name>/status` topic. If current status is `NO_GOAL`, an empty array is published.

**`protected void PublishFeedback()`**

Publishes current stored `action.action_feedback` with current [`ActionStatus`](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/Actionlib/ActionStatus.cs) and [`GoalID`](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/MessageTypes/Actionlib/msg/GoalID.cs) and publishes feedback to `<action name>/feedback` topic.

**`protected void PublishResult()`**

Publishes current stored `action.action_result` with current [`ActionStatus`](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/Actionlib/ActionStatus.cs) and [`GoalID`](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/MessageTypes/Actionlib/msg/GoalID.cs) and publishes feedback to `<action name>/feedback` topic.

**`protected ActionStatus GetStatus()`**

Returns the current [`ActionStatus`](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/Actionlib/ActionStatus.cs). Note that this will return `NO_GOAL` which is not a part of ROS standard [`GoalStatus`](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/MessageTypes/Actionlib/msg/GoalStatus.cs).

**`protected virtual void Log(string log) { }`/`protected virtual void LogWarning(string log) { }`/`protected virtual void LogError(string log) { }`**

Allows user to override to direct log messages to appropriate streams. Doesn't do anything by default.

### 3.4 Server Life Cycle

On construction, the server connects to provided `serverURL`.

To start advertising and subscribing, please call `Start()`. Note that `Start()` doesn't spin the server and without a spinning method, server will terminate.

`Stop()` will unadvertise and unsubscribe all topics and close the socket it is using.

</details>

----
© Siemens AG, 2017-2025