When you just want to do a simple call, this is the easiest approach!

Create the _WebService_ with the url and the namespace *(optional)*. If you don't provide the namespace, the default "http://tempuri.org/" will be used.
When call the Invoke method, inform which web method you want and what is the return type.
```cs
var wsCon = new WebService("http://localhost/XitSoap/ProductService.asmx");
var result = wsCon.Invoke<Product>("GetProduct");
```
**2 Lines. Request done!**