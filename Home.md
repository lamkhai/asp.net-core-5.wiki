Welcome to the asp.net-core-5 wiki!

I collect the knowledge about .NET in this wiki. Maybe some pages are written by me.

Many thanks.

# Documentation

## MS

- ### [Security and Identity](https://github.com/lamkhai/asp.net-core-5/wiki/Security-and-Identity)

  - #### [Authentication](https://github.com/lamkhai/asp.net-core-5/wiki/Authentication)
    - #### [Introduction to Identity](https://github.com/lamkhai/asp.net-core-5/wiki/Introduction-to-Identity)
    - #### [Scaffold Identity](https://github.com/lamkhai/asp.net-core-5/wiki/Scaffold-Identity)
    - #### [External Provider Authentications](https://github.com/lamkhai/asp.net-core-5/wiki/External-Provider-Authentications)
      - #### [Google Authentication](https://github.com/lamkhai/asp.net-core-5/wiki/Google-Authentication)
      - #### [Facebook Authentication](https://github.com/lamkhai/asp.net-core-5/wiki/Facebook-Authentication)
      - #### [Microsoft Authentication](https://github.com/lamkhai/asp.net-core-5/wiki/Microsoft-Authentication)
      - #### [Twitter Authentication](https://github.com/lamkhai/asp.net-core-5/wiki/Twitter-Authentication)
    - #### [Policy Schemes](https://github.com/lamkhai/asp.net-core-5/wiki/Policy-Schemes)
    - #### [Account confirmation and password recovery](https://github.com/lamkhai/asp.net-core-5/wiki/Account-confirmation-and-password-recovery)
    - #### [Enable QR code generation in Identity](https://github.com/lamkhai/asp.net-core-5/wiki/Enable-QR-code-generation-in-Identity)

  - #### [Authorization](https://github.com/lamkhai/asp.net-core-5/wiki/Authorization)
    - #### [Create a Web App with Authorization](https://github.com/lamkhai/asp.net-core-5/wiki/Create-a-Web-App-with-Authorization)
    - #### [Resource-based Authorization](https://github.com/lamkhai/asp.net-core-5/wiki/Resource-based-Authorization)
    - #### [Limit Identity by Scheme](https://github.com/lamkhai/asp.net-core-5/wiki/Limit-Identity-by-Scheme)

  - #### [Data Protection](https://github.com/lamkhai/asp.net-core-5/wiki/Data-Protection)

  - #### Secrets Management:
    - #### [Safe Storage of App Secrets in Development](https://github.com/lamkhai/asp.net-core-5/wiki/Safe-Storage-of-App-Secrets-in-Development)

  - #### [Enforce HTTPS](https://github.com/lamkhai/asp.net-core-5/wiki/Enforce-HTTPS)
  - #### [XSRF/CSRF Prevention](https://github.com/lamkhai/asp.net-core-5/wiki/XSRF-CSRF-Prevention)
  - #### [Open Redirect Attacks](https://github.com/lamkhai/asp.net-core-5/wiki/Open-Redirect-Attacks)
  - #### [Cross-Site Scripting (XSS) Attacks](https://github.com/lamkhai/asp.net-core-5/wiki/Cross-Site-Scripting-(XSS)-Attacks)
  - #### [Cross Origin Resource Sharing (CORS)](https://github.com/lamkhai/asp.net-core-5/wiki/Enable-Cross-Origin-Requests-(CORS))

# In doing research

- ## [IdentityServer4](https://duendesoftware.com/)
  - ### [Documentation](https://docs.identityserver.io/en/latest/index.html)
- ## [Microsoft identity platform](https://docs.microsoft.com/en-us/azure/active-directory/develop/)
- ## [OAuth 2.0](https://oauth.net/2)
- ## [OIDC](https://openid.net/connect)
- ## [Orchard Core](https://www.orchardcore.net)

- ## Git
  - ### [Identity](https://github.com/dotnet/AspNetCore/tree/main/src/Identity)

- ## [Security and Identity:](https://github.com/lamkhai/asp.net-core-5/wiki/Security-and-Identity)
  - [SQL injection attacks](https://docs.microsoft.com/en-us/ef/core/querying/raw-sql)
  - ### [Authentication:](https://github.com/lamkhai/asp.net-core-5/wiki/Authentication)
    - #### Introduction to Identity:
      - [Razor Class Library](https://docs.microsoft.com/vi-vn/aspnet/core/razor-pages/ui-class?view=aspnetcore-5.0&tabs=visual-studio)
    - [AddAuthentication](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.dependencyinjection.authenticationservicecollectionextensions.addauthentication)
    - [AddCookie](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.dependencyinjection.cookieextensions.addcookie)
    - [AddJwtBearer](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.dependencyinjection.jwtbearerextensions.addjwtbearer)
    - [ASP.NET Core Identity](https://docs.microsoft.com/vi-vn/aspnet/core/security/authentication/identity)
    - [AuthenticationBuilder.AddScheme](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.authentication.authenticationbuilder.addscheme)
    - [`AuthenticationHandler<TOptions>`](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.authentication.authenticationhandler-1)
    - [AuthenticateAsync](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.authentication.authenticationhttpcontextextensions.authenticateasync)
    - [AuthenticateResult](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.authentication.authenticateresult)
    - [AuthenticationTicket](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.authentication.authenticationticket)
    - [Azure Active Directory](https://docs.microsoft.com/en-us/azure/api-management/api-management-howto-protect-backend-with-aad)
    - [Azure Active Directory B2C (Azure AD B2C)](https://docs.microsoft.com/en-us/azure/active-directory-b2c/secure-rest-api?tabs=windows&pivots=b2c-user-flow)
    - [ChallengeAsync](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.authentication.authenticationhttpcontextextensions.challengeasync)
    - [ClaimsPrincipal](https://docs.microsoft.com/en-us/dotnet/api/system.security.claims.claimsprincipal)
    - [CookieAuthenticationDefaults.AuthenticationScheme](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.authentication.cookies.cookieauthenticationdefaults.authenticationscheme)
    - [ForbidAsync](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.authentication.authenticationhttpcontextextensions.forbidasync)
    - [HandleRemoteAuthenticateAsync](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.authentication.twitter.twitterhandler.handleremoteauthenticateasync)
    - [HttpContext.User](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.httpcontext.user#microsoft-aspnetcore-http-httpcontext-user)
    - [IAuthenticationHandler](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.authentication.iauthenticationhandler)
    - [IAuthenticationService](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.authentication.iauthenticationservice)
    - [JwtBearerDefaults.AuthenticationScheme](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.authentication.jwtbearer.jwtbearerdefaults.authenticationscheme)
    - [Middleware](https://docs.microsoft.com/vi-vn/aspnet/core/fundamentals/middleware)
    - [`RemoteAuthenticationHandler<TOptions>`](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.authentication.remoteauthenticationhandler-1)
    - [UseAuthentication](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.builder.authappbuilderextensions.useauthentication)
    - [UseEndpoints](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.builder.endpointroutingapplicationbuilderextensions.useendpoints)
    - [UseRouting](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.builder.endpointroutingapplicationbuilderextensions.userouting)