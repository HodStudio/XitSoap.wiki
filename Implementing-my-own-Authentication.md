XitSoap is only providing two types of authentication: Basic and Bearer Token. But it's not limited to that! You can create your **own Authentication method!**

Basically, you have to create a class and implements the _IAuthentication_ interface. This interface just have a property called _AuthenticationHeader_. When _XitSoap_ invokes the webService, it will add this property on the header _Authentication_. So, you need to provide the type.

### Bearer Token Authentication (for example)
```cs
namespace HodStudio.XitSoap.Authentication
{
    public class BearerTokenAuthentication : IAuthentication
    {
        public BearerTokenAuthentication(string token)
        {
            Token = token;
        }

        public string Token { get; set; }

        public string AuthenticationHeader
        {
            get { return $"Bearer {Token}"; }
        }
    }
}
```