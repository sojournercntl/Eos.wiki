In this section you learn how to create a custom PushNotification server, that is able to send messages to all registered clients. The registration, authentication process is already built in.

### Creating a new Server

1. To create a new server, you should first create a new class and let it inherit `EosCoreServer`.
```csharp
public class Server: EosCoreServer
{
}
```

2. The `EosCoreServer` can be started by calling the `Start` method. It has the following signature. `base.Start(_portUdp,registration_time_ms,check_interval_ms,own_ip,_portTcp);`.

3. To create a custom authentication for the user in the pushnotfication registration process, use the following method in the class:
```csharp
public override bool ValidateAccessKey(byte[] key)
{
     Console.WriteLine(DateTime.Now.ToString()+ "> Server | Validating Access Key");
     return base.ValidateAccessKey(key);
}
```

4. You can also use methods inherited from the ReactorServer directly.
`public override void ReactorServerOnClientConnectedEvent(ReactorVirtualClient c)` or `public override void ReactorServerOnClientConnectionSecuredEvent(ReactorVirtualClient c)` or `public override void ReactorServerOnClientCrashedEvent(ReactorVirtualClient c)` or `public override void ReactorServerOnClientDisconnectedEvent(ReactorVirtualClient c)` and many more...


