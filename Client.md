Creating a custom push notification client is simple. The following steps are required to get a working prototype of a client which is powered by Eos.

### Development Steps

1. Create a new class that represents your client. It must inherit `EosCoreClient`.
```csharp
public class Client : EosCoreClient
{

}
```
2. If you want to ensure only one instance is running in the process, make the class a thread safe singleton.
3. To customize events and handle push notifications, `override` the corresponding methods.
The following methods can be overridden, but you should call the the base method also.
```csharp
public override void OnSecuredEvent() {} // <-- Called when the connection is secured
protected override void HandlePushMessage(EosPacket p) {} // <-- Called when a push notification is received
public override void OnConnectedEvent() {} // <-- When the registration process connects
public override void OnCrashedEvent() {} // <-- Crash (Client/Server)
public override void OnDisconnectedEvent() {} // <-- Server closed connection

// Methods that handle TCP Packets
public override void OnPacketReceivedEvent(byte[] data)
{
      // Work with the ReactorPacket here --> Then call...
      base.OnPacketReceivedEvent(data);
}
```
By overriding the `HandlePushMessage` method, you can define your custom behavior.

4. Start the client
To start the client, call the start method with the required parameters. (Useridentification, ACCESS KEY, _portUDP, _portTCP, IP/Hostname)