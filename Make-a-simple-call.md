When you just want to do a simple call, this is the easiest approach!

Create the _WebService_ with the url and the namespace *(optional)*. If you don't provide the namespace, the default "http://tempuri.org/" will be used.
When call the Invoke method, inform which web method you want and what is the return type.
```cs
var wsCon = new WebService("http://localhost/XitSoap/ProductService.asmx");
var result = wsCon.Invoke<Product>("GetProduct");
```
**2 Lines. Request done!**

### _And if I want to provide the namespace, will it take too much effort?_
No. The **WebService** constructor has a overload where you can provide the namespace.
```cs
var wsCon = new WebService("http://localhost/XitSoap/ProductService.asmx", "http://tempuri.org/");
var result = wsCon.Invoke<Product>("GetProduct");
```
**Still 2 Lines. Request done!**