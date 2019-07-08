Often services are designed to work in a cluster of services: in other words, Service A needs Service B and Service C to complete a task. In ServiceActor developer can put more than one service in a single domain or aggregate. Services that belong to the same aggregate share a single calling queue.

![Calling flow in service group without a domain](https://cdn-images-1.medium.com/max/1600/1*Ibt9wx-FydiOilhSpgE1iw.png)

![Calling flow in service domain](https://cdn-images-1.medium.com/max/1600/1*F0c9UbKnOAIMdQnGe8t_tA.png)

Linking more than one services in a single domain or aggregate is as simple as applying the ServiceDomain attribute to services interface.

Consider for example these 3 services:
```c#
    public interface IServiceA
    {
        void Method();
    }

    public interface IServiceB
    {
        void Method();
    }

    public interface IServiceC
    {
        void Method();
    }

    class ServiceA : IServiceA
    {
        private readonly IServiceB _serviceB;

        public ServiceA(IServiceB serviceB)
        {
            _serviceB = serviceB;
        }

        public void Method()
        {
            Console.WriteLine("Executing Service A");
            Console.WriteLine("Calling Service B From A");
            _serviceB.Method();
        }
    }

    class ServiceB : IServiceB
    {
        private readonly IServiceC _serviceC;

        public ServiceB(IServiceC serviceB)
        {
            _serviceC = serviceB;
        }
        public void Method()
        {
            Console.WriteLine("Executing Service B");
            Console.WriteLine("Calling Service C From B");
            _serviceC.Method();
        }
    }

    class ServiceC : IServiceC
    {
        public void Method()
        {
            Console.WriteLine("Executing Service C");
        }
    }

    class Program
    {
        static void Main()
        {
            var serviceC = ServiceRef.Create<IServiceC>(new ServiceC());
            var serviceB = ServiceRef.Create<IServiceB>(new ServiceB(serviceC));
            var serviceA = ServiceRef.Create<IServiceA>(new ServiceA(serviceB));

            Task.WaitAll(
                Task.Factory.StartNew(() => serviceA.Method()),
                Task.Factory.StartNew(() => serviceB.Method()),
                Task.Factory.StartNew(() => serviceC.Method()));

            Console.Read();
        }
    }
```
Running the code you'll get something like this:
```
Executing Service B
Calling Service C From B
Executing Service A
Calling Service B From A
Executing Service C
Executing Service B
Calling Service C From B
Executing Service C
Executing Service C
```
Service A, B, and C are executed concurrently: i.e. each service method is executed atomically but in the whole can happen that different threads execute concurrently all of them.

Applying a ServiceDomain attribute, ServiceActor will create a single call queue so that while for example, Service A is executing its _Method_ no other thread can execute methods from other 2 services.
```c#
    [ServiceDomain("MY-DOMAIN")]
    public interface IServiceA
    {
        void Method();
    }

    [ServiceDomain("MY-DOMAIN")]
    public interface IServiceB
    {
        void Method();
    }

    [ServiceDomain("MY-DOMAIN")]
    public interface IServiceC
    {
        void Method();
    }
```
and this is the output from the execution of the test program:

```
Executing Service B
Calling Service C From B
Executing Service C
Executing Service C
Executing Service A
Calling Service B From A
Executing Service B
Calling Service C From B
Executing Service C
```