The following patterns have been built in the Lighthouse Client and the Lighthouse Server.

### Singleton

The singleton pattern has been built into the `LighthouseClient` and the `LighthouseServer`.

This pattern ensures that the process only has one single instance of a class running. By doing this, we can ensure only one client/server is running.

##### Example

```csharp
public class Server: EosCoreServer
    {
        private static Server _instance = null;
        private static readonly object padlock = new object();

        private const int _portTcp = 5022;
        private const int _portUdp = 5023;
        private Timer _timer;

        public static Server Instance
        {
            get
            {
                lock (padlock)
                {
                    if(_instance == null)
                        _instance = new Server();
                    return _instance;
                }
            }
        }

        private Server()
        {
            base.Start(_portUdp,1000*20,1000,IPTool.GetLocalIPAddress(),_portTcp);
            _timer = new Timer(SendSignal, "LIGHTHOUSE", 0, 1000);
        }

        //... more code....
    }
```

### Strategy

The strategy pattern provides different methods of achieving the same task. In the EosExampleServer it is used to create a send strategy:

```csharp
ISendStrategy strategy = new ConcreteDefaultSender();
strategy.SendPacket(notification.CreatePacket(),this,username);
```

### Proxy

The proxy pattern is used in the *Reactor Framework* (Reactor.dll) itself.

The proxy pattern is a new layer, that hides complex functionality and hides functionality. It is used to hide the Reactor Framework Server functionality and still provide control over different aspects of the service.

### Observer

The observer pattern is implemented in the `Lighthouse Client`.

The observer pattern provides functionality to listen to 'events' and subscribe to them. In Eos we use c# events and a custom observer pattern in the client.

The subject is the Lighthouse Client which notifies all the subscribers, one a new push message comes in.

##### Example

```csharp
public interface IObserver
{
    void Update(EosPacket packet);
}
```

```csharp
public interface ISubject
{
    void Attach(IObserver observer);

    void Detach(IObserver observer);

    void Notify(EosPacket packet);

}
```

```csharp
public class LighthouseController : IObserver
{
    // ... code
}
```

```csharp
public class Client : EosCoreClient, ISubject
    {
        private List<IObserver> _observers = new List<IObserver>();

        public void Attach(IObserver observer)
        {
            _observers.Add(observer);
        }

        public void Detach(IObserver observer)
        {
            _observers.Remove(observer);
        }

        public void Notify(EosPacket packet)
        {
            foreach (var o in _observers)
            {
                o.Update(packet);
            }
        }
    }
```

### Factory

![Image](https://github.com/sojournercntl/Eos/raw/master/Images/LighthouseServerExample.PNG)

The factory pattern is implemented in the `Lighthouse Server`.

It is used to create new objects. In this example the factory is creating PushNotification Packets. The only packets currently created are Timestamp Packets, but you can extend it and create more.

```csharp
    public interface INotification
    {

        NotificationType Type { get; set; }
        string Message { get; set; }

        EosPacket CreatePacket();
    }

    public class TimeNotification : INotification
    {
        public NotificationType Type { get; set; }
        public string Message { get; set; }

        public EosPacket CreatePacket()
        {
            EosPacket p = new EosPacket();
            p.Type = EosPacketType.Message;
            p.Data.Add(Encoding.Unicode.GetBytes(Message));
            return p;
        }
    }

    public class NotificationFactory
    {
        private static NotificationFactory _instance = null;
        private static object padlock = new object();

        public static NotificationFactory Instance
        {
            get
            {
                lock (padlock)
                {
                    if(_instance == null)
                        _instance = new NotificationFactory();
                    return _instance;
                }
            }
        }


        private NotificationFactory()
        {

        }

        public INotification CreateNotification(NotificationType type)
        {
            switch (type)
            {
                case NotificationType.Text:
                    throw new NotImplementedException();
                case NotificationType.Time:
                    TimeNotification tn = new TimeNotification();
                    tn.Type = type;
                    tn.Message = DateTime.Now.ToString();
                    return tn;
                default:
                    throw new NotImplementedException();
            }
        }

    }

    public enum NotificationType
    {
        Time,Text
    }
```

### MVC

![Image](https://github.com/sojournercntl/Eos/raw/master/Images/LighthouseClientExample.PNG)

The model-view-controller pattern is used in the WPF Lighthouse Client.

The Lighthouse Example Client, uses the MVC pattern, to make exchangeable layers.

### Command Pattern

Undo/Redo functionality for Visualizing ingoing push notifications.

The command pattern is used to create undo/redo functionality. By doing this, the user can click the undo button and undo the last received message (remove it from the UI) or redo it and place it in the UI again.

The different commands can also be extended.

```csharp
public class CommandManager
    {
        private List<ICommand> undoStack = new List<ICommand>();
        private List<ICommand> redoStack = new List<ICommand>();

        private LighthouseController controller;

        public CommandManager(LighthouseController cntl)
        {
            controller = cntl;
        }

        public void AddMessage(string message)
        {
            controller.mw.Dispatcher.Invoke(new Action(() =>
            {
                VisualNotification vn = new VisualNotification();
                vn.lbl_message.Content = message;
                MessageVisualize m = new MessageVisualize(vn, controller.mw);
                undoStack.Add(m);
            }));
        }

        public void Undo()
        {
            ICommand com = undoStack[undoStack.Count - 1];
            com.Undo();
            undoStack.Remove(com);
            redoStack.Add(com);
        }

        public void Redo()
        {
            ICommand com = redoStack[redoStack.Count - 1];
            com.Redo();
            redoStack.Remove(com);
            undoStack.Add(com);
        }

    }


    public interface ICommand
    {
        void Undo();

        void Redo();

    }

    public class MessageVisualize : ICommand
    {
        private MainWindow mw;
        private VisualNotification vn;

        public MessageVisualize(VisualNotification v, MainWindow m)
        {
            mw = m;
            vn = v;
            mw.stack_messages.Children.Add(vn);
        }

        public void Undo()
        {
            mw.stack_messages.Children.Remove(vn);
        }

        public void Redo()
        {
            mw.stack_messages.Children.Add(vn);
        }
    }

```