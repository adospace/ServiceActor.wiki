ServiceActor works perfectly fine with async/await.
For example, take this FilePrinter implementation:

```c#
    public interface IAsyncPrinter
    {
        Task PrintAsync(string line);
    }

    class FilePrinter : IAsyncPrinter
    {
        public const string TargetPath = @"d:\temp\printer.txt";
        public async Task PrintAsync(string line)
        {
            //Sync context is restored after each await call, so thread is always the same
            //until the method returns
            foreach (var lineChar in line)
                await File.AppendAllTextAsync(TargetPath, lineChar.ToString());
            await File.AppendAllTextAsync(TargetPath, Environment.NewLine);
        }
    }

    class Program
    {
        static void Main()
        {
            File.Delete(FilePrinter.TargetPath);
            var printer = ServiceActor.ServiceRef.Create<IAsyncPrinter>(new FilePrinter());
            Task.WaitAll(
                printer.PrintAsync("Print From Thread1"),
                printer.PrintAsync("Print From Thread2"));
        }
    }
```
_PrintAsync_ is execute one at time, so if you open the target file you'll find that each line has been written correctly.
NOTE: Of course it can happen that "Print From Thread2" appears before "Print From Thread1" but this is caused by how os synchronizes execution between printer tasks.

As you probably noticed it's not required to wait for the print job to complete (as it's instead required in the getting started sample invoking void method _Print()_) because Task methods are instead awaited by default.

To show a bit more complex example consider this (_IPrinter_ from getting started page)

```c#
    class CoolPrinter : IAsyncPrinter, IPrinter
    {
        public const string TargetPath = @"d:\temp\printer.txt";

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

        public async Task PrintAsync(string line)
        {

            foreach (var lineChar in line)
                await File.AppendAllTextAsync(TargetPath, lineChar.ToString());

            await File.AppendAllTextAsync(TargetPath, Environment.NewLine);

            //it's prefectly fine call Print() method here because no other thread is entering it
            Print(line + "(console)");
        }
    }

    class Program
    {
        static void Main()
        {
            File.Delete(FilePrinter.TargetPath);
            var coolPrinter = new CoolPrinter();
            var coolPrinterAsConsole = ServiceActor.ServiceRef.Create<IPrinter>(coolPrinter);
            var coolPrinterAsFilePrinter = ServiceActor.ServiceRef.Create<IAsyncPrinter>(coolPrinter);

            Task.WaitAll(
                coolPrinterAsFilePrinter.PrintAsync("Print From Task 1"),
                Task.Factory.StartNew(() => coolPrinterAsConsole.Print("Print From Task 2")),
                coolPrinterAsFilePrinter.PrintAsync("Print From Task 3"),
                Task.Factory.StartNew(() => coolPrinterAsConsole.Print("Print From Task 4")));

            Console.Read();
        }
    }
```

The output could be something like this (again order of lines can change):
```
Print From Task 1(console)
Print From Task 3(console)
Print From Task 2
Print From Task 4
```
and file content is:
```
Print From Task 1
Print From Task 3
```
