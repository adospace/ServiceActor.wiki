Integrating ServiceActor wrappers with dependency injection frameworks should be pretty easy but of course, this depends too from overall project complexity.

Revisiting demo services from [https://github.com/adospace/ServiceActor/wiki/Service-domains](Service domains page) this is a possible integration with Microsoft DI framework:

```c#
    class Program
    {
        static IServiceProvider BuildServices()
        {
            var serviceCollection = new ServiceCollection();

            serviceCollection.AddTransient(sp => ServiceRef.Create<IServiceA>(new ServiceA(sp.GetService<IServiceB>())));
            serviceCollection.AddTransient(sp => ServiceRef.Create<IServiceB>(new ServiceB(sp.GetService<IServiceC>())));
            serviceCollection.AddTransient(sp => ServiceRef.Create<IServiceC>(new ServiceC()));

            return serviceCollection.BuildServiceProvider();
        }


        static void Main()
        {
            var services = BuildServices();

            Task.WaitAll(
                Task.Factory.StartNew(() => services.GetService<IServiceA>().Method()),
                Task.Factory.StartNew(() => services.GetService<IServiceB>().Method()),
                Task.Factory.StartNew(() => services.GetService<IServiceC>().Method()));

            Console.Read();
        }
    }
```

