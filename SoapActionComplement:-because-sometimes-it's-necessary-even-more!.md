A user reported to us that on his webService, the call needs to have more one information on the SOAPAction header. On the old implementation, the SOAPAction was generated based on the Namespace + method name. But, as it was not enough, we create a possibility to go further!

Now, when call the method _Invoke_, you can pass more one parameter, the SoapActionComplement. This parameter will be inserted on the SOAPAction header. See the example below:

```cs
var wsCon = new WebService("http://localhost/XitSoap/ProductService.asmx", "http://schemas.hodstudio.com/HodStudio.Services.ProductService/2.0");
wsCon.AddParameter("Name", "product 01");
var result = wsCon.Invoke<Product>("SearchProduct", "IProductService");
```

**SOAPAction: "http://schemas.hodstudio.com/HodStudio.Services.ProductService/2.0/IProductService/SearchProduct"**
_namespace_/_SoapActionComplement_/_methodName_

***

This was a request by the user [[maracuja-juice|https://github.com/maracuja-juice]] on [Create new parameter SoapActionComplement](https://github.com/HodStudio/XitSoap/issues/3).