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
        await Task.Delay(2000);

        _images.Add(new ImageStuff() { Url = url, Data = new byte[] { 0x01 } });
    }
}
```
Calling it through ServiceActor is pretty easy as well:
```c#
var imageService = ServiceRef.Create<IImageService>(new ImageServiceAsync());

await imageService.GetOrDownloadAsync("https://myimage");

Assert.AreEqual(1, imageService.Images.Count);
Assert.AreEqual("https://myimage", imageService.Images[0].Url);
Assert.IsTrue(imageService.Images[0].Data.Length > 0);
```
So far so good, a service reference is acquired than _GetOrDownloadAsync_ method is called and in sequence _imageService.Images_ is tested a few times to assert that download operation has been correctly executed.