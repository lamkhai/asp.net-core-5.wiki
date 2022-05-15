## Table of Contents

- [Overview](#1-overview)
- [Create a Web app with authentication](#2-create-a-web-app-with-authentication)
  - [Apply migrations](#21-apply-migrations)
  - [Configure Identity services](#22-configure-identity-services)

## 1. Overview

ASP.NET Core Identity:
- Is an API that supports user interface (UI) login functionality.
- Manages users, passwords, profile data, roles, claims, tokens, email confirmation, and more.

Users can create an account with the login information stored in Identity or they can use an external login provider. Supported external login providers include [Facebook, Google, Microsoft Account, and Twitter](https://github.com/lamkhai/asp.net-core-5/wiki/External-Provider-Authentications).

How to globally require all users to be authenticated, see [Require authenticated users](https://github.com/lamkhai/asp.net-core-5/wiki/Create-a-Web-App-with-Authorization).

Scaffold [Identity](https://github.com/lamkhai/asp.net-core-5/wiki#identity) and view the generated files to review the template interaction with Identity.

Identity is typically configured using a SQL Server database to store user names, passwords, and profile data. Alternatively, another persistent store can be used, for example, Azure Table Storage.

[Microsoft identity platform](https://github.com/lamkhai/asp.net-core-5/wiki/Home/_edit#microsoft-identity-platform) is:
- An evolution of the Azure Active Directory (Azure AD) developer platform.
- Unrelated to ASP.NET Core Identity.

ASP.NET Core Identity adds UI login functionality to ASP.NET Core web apps. To secure web APIs and SPAs, use one of the following:
- [Azure Active Directory](https://github.com/lamkhai/asp.net-core-5/wiki#authentication-1)
- [Azure Active Directory B2C (Azure AD B2C)](https://github.com/lamkhai/asp.net-core-5/wiki#authentication-1)
- [IdentityServer4](https://github.com/lamkhai/asp.net-core-5/wiki#identityserver4)

[IdentityServer4](https://github.com/lamkhai/asp.net-core-5/wiki#documentation-1) is an OpenID Connect and OAuth 2.0 framework for ASP.NET Core. IdentityServer4 enables the following security features:
- Authentication as a Service (AaaS)
- Single sign-on/off (SSO) over multiple application types
- Access control for APIs
- Federation Gateway

## 2. Create a Web app with authentication

Create an ASP.NET Core Web Application project with Individual Accounts.
[>> Example](https://github.com/lamkhai/asp.net-core-5/commit/dfe7dfa86905c13e57514b654ff842cd6f435c7b)

Then the generated project provides ASP.NET Core Identity as a `Razor Class Library`. The Identity Razor Class Library exposes endpoints with the Identity area:
- /Identity/Account/Login
- /Identity/Account/Logout
- /Identity/Account/Manage

### 2.1. Apply migrations

Apply the migrations to initialize the database.
> PM> Update-Database

### 2.2. Configure Identity services

Services are added in `ConfigureServices`. The typical pattern is to call all the `Add{Service}` methods, and then call all the `services.Configure{Service}` methods. [>> Example](https://github.com/lamkhai/asp.net-core-5/commit/7f066e14da348e8fec7043638ef407f058bcccdc)

Identity is enabled by calling `UseAuthentication`. `UseAuthentication` adds authentication `middleware` to the request pipeline.

The template-generated app doesn't use [authorization](https://github.com/lamkhai/asp.net-core-5/wiki/Create-a-Web-App-with-Authorization). `app.UseAuthorization` is included to ensure it's added in the correct order should the app add authorization. `UseRouting`, `UseAuthentication`, `UseAuthorization`, and `UseEndpoints` must be called in the order.
```c#
public class Startup
{
    public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
    {
        app.UseRouting();

        app.UseAuthentication();
        app.UseAuthorization();

        app.UseEndpoints(endpoints =>
        {
        });
    }
}
```