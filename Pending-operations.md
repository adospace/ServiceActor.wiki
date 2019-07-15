Is often required to issue asynchronous operations inside service methods. 

Take for example this image download service:

```c#
public class ImageStuff
{
    public string Url { get; set; }

    public byte[] Data { get; set; }
}

public interface IImageService
{
    IList<ImageStuff> Images { get; }

    Task GetOrDownloadAsync(string url);
}}
```
Our first implementation of _IImageService_ could be something like:
```c#
private class ImageServiceAsync : IImageService
{
    private readonly List<ImageStuff> _images = new List<ImageStuff>();
    public IList<ImageStuff> Images => _images.ToList();

    public async Task GetOrDownloadAsync(string url)
    {
        //simulate image download
        Console.WriteLine($"Downloading {url}");
        await Task.Delay(1000);
        Console.WriteLine($"Downloaded {url}");

        _images.Add(new ImageStuff() { Url = url, Data = new byte[] { 0x01 } });
    }
}
```
Calling it through ServiceActor is pretty easy as well (_SimpleCallMonitorTracer_ is taken from [Monitor service calls](https://github.com/adospace/ServiceActor/wiki/Monitor-service-calls) page):
```c#
var callTracer = new SimpleCallMonitorTracer();
ActionQueue.BeginMonitor(callTracer);

try
{
    await imageService.GetOrDownloadAsync("https://myimage");

    Assert.AreEqual(1, imageService.Images.Count);
}
finally
{
    ActionQueue.ExitMonitor(callTracer);
}
```
So far so good, a service reference is acquired than _GetOrDownloadAsync_ method is called and in sequence _imageService.Images_ is tested to assert that download operation has been correctly executed.
Looking at console output you should see something like this:
```
Entering Void <GetOrDownloadAsync>b__0()
Exit Void <GetOrDownloadAsync>b__0()
Entering Void <get_Images>b__0()
Exit Void <get_Images>b__0()
```
Consider we now want to download more images concurrently, something as easy as:
```c#
Task.WaitAll(
    Enumerable
        .Range(1, 5)
        .Select(i => Task.Factory.StartNew(async () =>
        {
            await imageService.GetOrDownloadAsync("https://myimage" + i);
        }))
        .ToArray());

Assert.AreEqual(5, imageService.Images.Count);
```
this is the console out:
```
Test Name:	TestImageServiceAsyncMultiple
Test Outcome:	Passed
Result StandardOutput:	
Entering Void <GetOrDownloadAsync>b__0()
Downloading https://myimage1
Downloaded https://myimage1
Exit Void <GetOrDownloadAsync>b__0()
Entering Void <GetOrDownloadAsync>b__0()
Downloading https://myimage3
Downloaded https://myimage3
Exit Void <GetOrDownloadAsync>b__0()
Entering Void <GetOrDownloadAsync>b__0()
Downloading https://myimage2
Downloaded https://myimage2
Exit Void <GetOrDownloadAsync>b__0()
Entering Void <GetOrDownloadAsync>b__0()
Downloading https://myimage5
Downloaded https://myimage5
Exit Void <GetOrDownloadAsync>b__0()
Entering Void <GetOrDownloadAsync>b__0()
Downloading https://myimage4
Downloaded https://myimage4
Exit Void <GetOrDownloadAsync>b__0()
Entering Void <get_Images>b__0()
Exit Void <get_Images>b__0()
```
One important thing to note here is that calls are issued one at time, i.e. images are downloaded one at time. This is something quite easy to understand: while task is awaiting inside _GetOrDownloadAsync_ ServiceActor doesn't allow any other thread to enter Service methods. This is by design and it's something we need/want; anyway in this circumstance  our service doesn't perform very well as it could easily download more than one image concurrently.
This is the reason behind PendingOperation feature of ServiceActor.
Instead of awaiting inside the method we could register a pending operation in ServiceActor and returns control to caller: when image is downloaded in the ContinueWith() callback we could signal that operation is completed.
```c#
public Task GetOrDownloadAsync(string url)
{
    //simulate image download
    var downloadedEvent = new AutoResetEvent(false);
    Console.WriteLine($"Downloading {url}");
    Task.Delay(5000).ContinueWith(_=> 
    {
        Console.WriteLine($"Downloaded {url}");
        _images.Add(new ImageStuff() { Url = url, Data = new byte[] { 0x01 } });
        downloadedEvent.Set();
    });

    ServiceRef.RegisterPendingOperation(this, downloadedEvent);

    return Task.CompletedTask;
}
```
and this is the output:
```
Entering Void <GetOrDownloadAsync>b__0()
Downloading https://myimage1
Exit Void <GetOrDownloadAsync>b__0()
Entering Void <GetOrDownloadAsync>b__0()
Downloading https://myimage2
Exit Void <GetOrDownloadAsync>b__0()
Entering Void <GetOrDownloadAsync>b__0()
Downloading https://myimage3
Exit Void <GetOrDownloadAsync>b__0()
Entering Void <GetOrDownloadAsync>b__0()
Downloading https://myimage4
Exit Void <GetOrDownloadAsync>b__0()
Entering Void <GetOrDownloadAsync>b__0()
Downloading https://myimage5
Exit Void <GetOrDownloadAsync>b__0()
Downloaded https://myimage5
Downloaded https://myimage4
Downloaded https://myimage3
Downloaded https://myimage2
Downloaded https://myimage1
Entering Void <get_Images>b__0()
Exit Void <get_Images>b__0()
```
Images are now downloaded concurrently but GetOrDownloadAsync() calls it's still blocking so that Task.WaitAll() returns only after all images are downloaded