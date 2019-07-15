While system grows, number of services and calls between them could easily became large and hard to diagnose.
ServiceActor provides a simple way to trace calls to services registering a monitor object using _ActionQueue.RegisterMonitor()_.
Following it's shown a simple monitor that just trace when a call enter and exit from a method/property of an object:

```c#
//sample implementation not suitable for production scenarios
public class SimpleCallMonitorTracer : IActionCallMonitor
{
    public void EnterMethod(CallDetails callDetails)
    {
        Console.WriteLine($"Entering {callDetails}");
    }

    public void ExitMethod(CallDetails callDetails)
    {
        Console.WriteLine($"Exit {callDetails}");
    }
}
```
and this is how one could register the monitor:
```c#
var callTracer = new SimpleCallMonitorTracer();
ActionQueue.BeginMonitor(callTracer);

try
{
    //services calls...
}
finally
{
    ActionQueue.ExitMonitor(callTracer);
}

```
**WARNING**: monitor methods are called "in-line": i.e. synchronously with the method calls BUT concurrently between services. This means that you need to pay attention to monitor class implementation trying to returns controls to caller as soon as possible and to access shared resources without expensive locks.