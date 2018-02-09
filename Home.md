# Welcome to the XitSoap wiki!
XitSoap is a library that replace the usage of the old Web References on Visual Studio.

For people that is concerned about code quality, the auto generated code when use some Web Reference is a completely shit. It has a lot of things that you normally you don't want to care about. And for this, we created the **_XitSoap_**!

## Benefits and Features
* Flexible to support any call
* Untie you from the web service model (no more classes with ugly names! 😃 )
* Simple to code, simple to use
* Invoke web methods using 2 lines of code (+*n* lines, depending on the number of parameters that you have to provide)

## Getting Started
* [[Referencing the Library|Referencing-the-Library]]
* [[Make a simple call|Make-a-simple-call]]
* [[Adding Parameters|Adding-Parameters]]
* [[Adding Authentication|Adding-Authentication]]
   * [[Implementing my own Authentication method|Implementing-my-own-Authentication]]
* [[Adding Custom Headers|Adding-Custom-Headers]]
* [[Calling a web method without use a typed return|Calling-a-web-method-without-use-a-typed-return]]
* [[Using the WsContract and the ServiceCatalog|Using-the-WsContract-and-the-ServiceCatalog]]
* [[Using the WsContract just to use the namespace|Using-the-WsContract-just-to-use-the-namespace]]
* [[Using the WsMapper: no more ugly properties!|Using-the-WsMapper:-no-more-ugly-properties!]]
* [[SoapActionComplement: because sometimes it's necessary even more!|SoapActionComplement:-because-sometimes-it's-necessary-even-more!]]

## Road Map _(in eternal construction!)_
Based on the feedback received, we are planing our next releases!
## ## 
### Version 2.2.0 in beta!!
Know more [[clicking here!|https://github.com/HodStudio/XitSoap/releases/tag/v2.2.0-beta]]

* **CookieContainer**: implementing [[CookieContainer #10|https://github.com/HodStudio/XitSoap/issues/10]].
* **NetStandard**: generating the library compatible with [[NetStandard #11|https://github.com/HodStudio/XitSoap/issues/11]].

### Future
* **WsStrip**: remove some part from the Xml returned from the response to have beautifier classes!