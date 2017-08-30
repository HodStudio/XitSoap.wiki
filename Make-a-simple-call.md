When you just want to do a simple call, this is the easiest approach!

Create the _WebService_ with the url. If you don't provide the namespace, the default tempuri.org will be used.
When call the Invoke method, inform which action you want.
```cs
var wsCon = new WebService("http://localhost/XitSoap/ProductService.asmx");
wsCon.Invoke("GetProduct");
var resultString = wsCon.ResultString;
```

If you want the XML returned by the request, you can use the property _ResultXml_.

**3 Lines. Request done!**