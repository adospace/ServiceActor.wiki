ServiceActor is a .NET standard library that let you integrate an Actor model paradigm in a service-oriented project. 

ServiceActor works by marshaling any call to methods/properties of the service (described by a standard .NET interface) through a "queue" (that is usually called mailbox of the actor) so that only one thread at a time can access the internal state of it.

![ServiceActor queue](https://cdn-images-1.medium.com/max/800/1*xjELmLxD56vQojbBntgTXg.png)

For example, consider a service that simply prints some text to console when its method _Print_ is called:

```c#
    public interface IPrinter
    {
        void Print(string line);
    }

    class Printer : IPrinter
    {
        public void Print(string line)
        {
            foreach (var lineChar in line)
            {
                Console.Write(lineChar);
                //simulate a delay caused by the printer doing its job
                Task.Delay(10);
            }

            Console.WriteLine();
        }
    }

    class Program
    {
        static void Main()
        {
            var printer = new Printer();
            Task.WaitAll(
                Task.Factory.StartNew(() => printer.Print("Print From Thread1")),
                Task.Factory.StartNew(() => printer.Print("Print From Thread2")));
        }
    }
```

running the program outputs something like this:
```
PPrriinntt  FFrormom  TThhrreeada1d
2

```
Implementation of `IPrinter` as it can't work in a multi-threading environment (it's not thread-safe). Some sort of _locking_  is required so that when Print code is executing no other thread can enter and take the console.

This implementation works better:

```c#    
    class ThreadSafePrinter : IPrinter
    {
        object _lockObject = new Object();

        public void Print(string line)
        {
            lock (_lockObject)
            {
                foreach (var lineChar in line)
                {
                    Console.Write(lineChar);
                    //simulate a delay caused by the printer doing its job
                    Task.Delay(10);
                }

                Console.WriteLine();
            }
        }
    }
```
Anyway if you are here probably knows problems related to locking resources and are interested in alternative ways to handle concurrency issues.
ServiceActor let you create a wrapper around _IPrinter_ service so that any call to _Print_ method is queued and served one at the time:

```c# 
        static void Main()
        {
            var printer = ServiceActor.ServiceRef.Create<IPrinter>(new Printer());
            Task.WaitAll(
                Task.Factory.StartNew(() => printer.Print("Print From Thread1")),
                Task.Factory.StartNew(() => printer.Print("Print From Thread2")));

            Console.Read();
        }
```
I'll invite you to debug the program setting a break-point inside the _Print_ method: you'll find that actually only one thread executes the print method at a time and also the code is called by a wrapper of the original service implementation.
You have also noticed that a _Console.Read()_ statement was introduced at the end of the _Main_: this is because by default ServiceActor call void methods (like Print method) without blocking so Task.WaitAll actually returns before the method print to console (contrary to what can appear it's actually a feature of ServiceActor).


