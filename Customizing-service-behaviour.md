By default, ServiceActor produces a wrapper for each method and property defined in the interface. Using attributes and ServiceRef.Create<> overloads one can customize how wrapper is created so controlling how service is accessed.

By default, any property(set) and void method are **NOT blocking** while property get and methods that return types (including Task and Task<>) are **blocking**

Take this service for example:
```c#
    public interface IService
    {
        int Property { get; set; }

        void Method1();

        int Method2();

        Task MethodAsync();

        Task<int> MethodAsyncReturnType();
    }

    class Service : IService
    {
        public int Property
        {
            get
            {
                Console.WriteLine("Executing Property get");
                return 0;
            }
            set
            {
                Console.WriteLine("Executing Property set");
            }
        }

        public void Method1()
        {
            Console.WriteLine("Executing void Method1()");
        }

        public int Method2()
        {
            Console.WriteLine("Executing int Method2()");
            return 0;
        }

        public async Task MethodAsync()
        {
            Console.WriteLine("Executing Task MethodAsync()");
            await Task.Delay(10);
        }

        public async Task<int> MethodAsyncReturnType()
        {
            Console.WriteLine("Executing Task<int> MethodAsyncReturnType()");
            await Task.Delay(10);
            return 0;
        }
    }

    class Program
    {
        static void Main()
        {
            var service = ServiceRef.Create<IService>(new Service());

            TestExecution(service).Wait();

            Console.Read();
        }

        static async Task TestExecution(IService service)
        {
            Console.WriteLine("Calling Property get");
            _ = service.Property;
            Console.WriteLine("Called Property get");

            Console.WriteLine("Calling Property set");
            service.Property = 1;
            Console.WriteLine("Called Property set");

            Console.WriteLine("Calling void Method1()");
            service.Method1();
            Console.WriteLine("Called void Method1()");

            Console.WriteLine("Calling int Method2()");
            service.Method2();
            Console.WriteLine("Called int Method2()");

            Console.WriteLine("Calling Task MethodAsync()");
            await service.MethodAsync();
            Console.WriteLine("CalledTask MethodAsync()");

            Console.WriteLine("Calling Task<int> MethodAsyncReturnType()");
            await service.MethodAsyncReturnType();
            Console.WriteLine("Called Task<int> MethodAsyncReturnType()");
        }
    }
```
Above execution generates this output:
```
Calling Property get
Executing Property get
Called Property get
Calling Property set
Called Property set
Calling void Method1()
Called void Method1()
Calling int Method2()
Executing Property set
Executing void Method1()
Executing int Method2()
Called int Method2()
Calling Task MethodAsync()
Executing Task MethodAsync()
CalledTask MethodAsync()
Calling Task<int> MethodAsyncReturnType()
Executing Task<int> MethodAsyncReturnType()
Called Task<int> MethodAsyncReturnType()
```
Property get is called but doesn't return until it's executed. Property set and void Method1(void) are both called in sequence but don't block calling code execution until a call to Method2() is issued. Then Property set first, Method1 second and finally Method2(int) are executed one at time and in sequence. The rest of calls are blocking.

Applying **BlockCallerAttribute** one can change this behavior:
```c#
    public interface IService
    {
        [BlockCaller()]
        int Property { get; set; }

        [BlockCaller()]
        void Method1();

        int Method2();

        Task MethodAsync();

        Task<int> MethodAsyncReturnType();
    }
```
Results in this output
```
Results in this output:
Calling Property get
Executing Property get
Called Property get
Calling Property set
Executing Property set
Called Property set
Calling void Method1()
Executing void Method1()
Called void Method1()
Calling int Method2()
Executing int Method2()
Called int Method2()
Calling Task MethodAsync()
Executing Task MethodAsync()
CalledTask MethodAsync()
Calling Task<int> MethodAsyncReturnType()
Executing Task<int> MethodAsyncReturnType()
Called Task<int> MethodAsyncReturnType()
```

Sometimes is even useful to let calling code pass through the queue and directly call service property/method. Applying **AllowConcurrentAccess** attribute to a property or method instruct ServiceActor to skip the queue.
Considering the _ICounterService_ from the home page one could let threads access the Count property concurrently without waiting for other threads eventually complete calls to _Increment_ method.

```c#
public interface ICounter
{
    [AllowConcurrentAccess]
    int Count { get; }

    void Increment();
}
```
Designer of the service must take care of any issues caused by accessing internal state concurrently, returning, for example, immutable objects or primitive types that can't be modified.
