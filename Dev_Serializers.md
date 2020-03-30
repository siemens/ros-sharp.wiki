# RosBridgeClient Serializers

[*The rosbridge protocol is a specification for sending JSON based commands to ROS.*](http://wiki.ros.org/rosbridge_suite)

In ROS# there are some options that you can choose to make (de-)serialization between the message packages and JSON based byte chunks. [.NET](https://docs.microsoft.com/en-us/dotnet/standard/serialization/system-text-json-overview) and [Newtonsoft](https://www.newtonsoft.com/json) are available JSON (de-)serialization tools in RosBridgeClient.

RosBridgeClient is designed to keep the serialization generic. New serializers can be added by implementing the [ISerializer](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/Serializers/ISerializer.cs) interface:
```
internal interface ISerializer
{
    byte[] Serialize<T>(T obj);
    DeserializedObject Deserialize(byte[] rawData);
    T Deserialize<T>(string JsonString);
}
internal abstract class DeserializedObject
{
    internal abstract string GetProperty(string property);
}
```
Note that the received byte array is first deserialized to *DeserializedObject* via `Deserialize(byte[] rawData)`, then the properties of this JSON object are extracted. Referring to [rosbridge protocol](https://github.com/RobotWebTools/rosbridge_suite/blob/develop/ROSBRIDGE_PROTOCOL.md#343-publish--publish-), the "msg" property contains a JSON object, which is deserialized into C# classes via `T Deserialize<T>(string JsonString);`.

Different JSON (de-)serialization libraries have their own type definitions for a JSON object, and fucntion definitions to extract properties from a JSON object. One should also implement the abstract class **DeserializedObject** accordingly.

You can see [NewtonsoftJsonSerializer.cs](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/Serializers/NewtonsoftJsonSerializer.cs) and [MicrosoftSerializer.cs](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/Serializers/MicrosoftSerializer.cs) as examples for implementations.

A ```RosSocket``` is instantiated by passing in the ISerializer implementation that you want to use.

Example:
```
// ...
RosSocket rosSocket = new RosSocket(IProtocol protocol, ISerializer serializer);
```

## Currently existing `ISerializer` interface implementations:

### 1. [.NET JSON Serializer](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/Serializers/MicrosoftSerializer.cs)

* .NET Framework 4.7.2 and later versions, find more info on its [documentation](https://docs.microsoft.com/en-us/dotnet/standard/serialization/system-text-json-overview).
* See the .NET dependencies [here](https://www.nuget.org/packages/System.Text.Json)

### 2. [Newtonsoft JSON Serializer](https://github.com/siemens/ros-sharp/blob/master/Libraries/RosBridgeClient/Serializers/NewtonsoftJsonSerializer.cs)

* An open source external library, see its documentation [here](https://www.newtonsoft.com/json/help/html/Introduction.htm)
* For platform compatibilities, please see the [issues](https://github.com/siemens/ros-sharp/issues?q=is%3Aissue+newtonsoft).

----
© Siemens AG, 2020
Author: Berkay Alp Cakal (berkay_alp.cakal.ct@siemens.com)
