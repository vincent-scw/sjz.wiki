## Thoughts
User signup/signin is always needed in interactive website. Implementing a full functional authentication/authorization system is burdensome. There are several things need to consider:
- Store username/password (secured)
- Store user profile (secured)
- Forget/Reset password
- ...

To keep the system simple, **sjz** only allow 3rd party login.

## How to achieve?
### [IdentityServer4](https://github.com/IdentityServer/IdentityServer4)
IdentityServer4 is the most popular open source OpenID Connect and OAuth 2.0 framework for ASP.NET Core.
The easiest way to implement an IdentityServer4 service is following its [Quickstarts](https://github.com/IdentityServer/IdentityServer4/tree/master/samples/Quickstarts) samples. It uses SqlServer as for data storage, and ASP.Net MVC Razer pages for client.

However, it is too much for **sjz**. In **sjz**, I created a simple page (login.html) for login, and some APIs to handle in the backend. The URLs for each endpoint can be configed as 
```csharp
services.AddIdentityServer(options =>
{
    options.IssuerUri = Environment.GetEnvironmentVariable("ISSUER");
    options.UserInteraction.LoginUrl = "/login.html";
    options.UserInteraction.LogoutUrl = "/Account/Signout";
    options.UserInteraction.ConsentUrl = "/Consent";
})
```

### OpenID
OpenID allows you to use an existing account to sign in to multiple websites, without needing to create new passwords. **sjz** allows to sign in with Github or Linkedin account.

To achieve, you need to include `AspNet.Security.OAuth.GitHub` and `AspNet.Security.OAuth.Linkedin` to the project. Then ConfigureServices as 
```csharp
services.AddAuthentication()
    .AddGitHub(options =>
    {
        options.SignInScheme = IdentityServerConstants.ExternalCookieAuthenticationScheme;
        options.ClientId = // Github Client Id;
        options.ClientSecret = // Github Client Secret;

        options.CallbackPath = new PathString("/oauth/github");
        options.SaveTokens = true;
    })
    .AddLinkedIn(options =>
    {
        options.SignInScheme = IdentityServerConstants.ExternalCookieAuthenticationScheme;
        options.ClientId = // Linkedin Client Id;
        options.ClientSecret = // Linkedin Client Secret;

        options.CallbackPath = new PathString("/oauth/linkedin");
        options.SaveTokens = true;
    });
```
After registering a new App in [Github OAuth Apps](https://github.com/settings/developers) and [Linkedin Apps](https://www.linkedin.com/developers/apps), you can copy the `ClientId` and `ClientSecret` to the code.

Notice `options.CallbackPath`, it should be exactly the relative path as registered in Callback/Redirect URLs.

### Data Storage
In the IdentityServer4 Quickstarts, it use SqlServer for data storage by default. But in **sjz**, the OAuth service will call User Profile Service to retrieve the user data.

### ProfileService
The default `Claims` included in OAuth token is very simple. To expose more information, `ProfileService` is created. This line `context.IssuedClaims.AddRange(context.Subject.Claims);` add more Claims (come from 3rd party) into `IssuedClaims`.

### Usage
In client service, adding below code.
```csharp
services.AddAuthentication("Bearer")
    .AddJwtBearer("Bearer", options =>
    {
        options.RequireHttpsMetadata = false;    // to simplify, use http
        // indicate OAuth service url, http://localhost:5010
        options.Authority = Environment.GetEnvironmentVariable("AUTHORITY"); 
        options.Audience = "imageapi";     // scope
    });
```