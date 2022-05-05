# Overview of ASP.NET Core Authentication

## Table of Contents

- [Overview](#1-overview)
- [In ConfigureServices](#2-in-configureservices)
- [In Configure](#3-in-configure)
- [Authentication Concepts](#4-authentication-concepts)
  - [Authentication Scheme](#41-authentication-scheme)
  - [Authentication Handler](#42-authentication-handler)
  - [`RemoteAuthenticationHandler<TOptions>` vs `AuthenticationHandler<TOptions>`](#43-remoteauthenticationhandlertoptions-vs-authenticationhandlertoptions)
  - [Authenticate](#44-authenticate)
  - [Challenge](#45-challenge)
  - [Forbid](#46-forbid)
- [Authentication Providers per Tenant](#5-authentication-providers-per-tenant)

## 1. Overview

Authentication is the process of determining a user's identity.<br>
Authorization is the process of determining whether a user has access to a resource. 

In ASP.NET Core, authentication is handled by the authentication service, `IAuthenticationService`, which is used by authentication `middleware`. The authentication service uses registered authentication handlers to complete authentication-related actions. Examples of authentication-related actions include:
- Authenticating a user.
- Responding when an unauthenticated user tries to access a restricted resource.

The registered authentication handlers and their configuration options are called "schemes".

## 2. In ConfigureServices

Authentication schemes are specified by registering authentication services in `Startup.ConfigureServices`:
- By calling a scheme-specific extension method after a call to `AddAuthentication` (such as `AddJwtBearer` or `AddCookie`, for example). These extension methods use `AuthenticationBuilder.AddScheme` to register schemes with appropriate settings.
- Less commonly, by calling `AuthenticationBuilder.AddScheme` directly.

To register authentication services and handlers for cookie and JWT bearer authentication schemes.<br>
The `AddAuthentication` parameter `JwtBearerDefaults.AuthenticationScheme` is the name of the scheme to use by default when a specific scheme isn't requested.

If multiple schemes are used, authorization policies (or authorization attributes) can [specify the authentication scheme (or schemes)](https://github.com/lamkhai/asp.net-core-5/wiki/Limit-Identity-by-Scheme) they depend on to authenticate the user. The cookie authentication scheme could be used by specifying its name (`CookieAuthenticationDefaults.AuthenticationScheme` by default, though a different name could be provided when calling `AddCookie`).

In some cases, the call to `AddAuthentication` is automatically made by other extension methods. For example, when using `ASP.NET Core Identity`, `AddAuthentication` is called internally.

[>> Example](https://github.com/lamkhai/asp.net-core-5/commit/1933d7f769025392ed3d7825dac36bfe62764431#diff-dff77120b1d8c31bbe0d685b8651920f32578360b6e978963ed6cd6b3db59987R23)

## 3. In Configure

The Authentication middleware is added in `Startup.Configure` by calling `UseAuthentication`. Calling `UseAuthentication` registers the middleware that uses the previously registered authentication schemes. _**Call `UseAuthentication` before any middleware that depends on users being authenticated. When using endpoint routing, the call to `UseAuthentication` must go:**_
- _**After `UseRouting`, so that route information is available for authentication decisions.**_
- _**Before `UseEndpoints`, so that users are authenticated before accessing the endpoints.**_

[>> Example](https://github.com/lamkhai/asp.net-core-5/commit/a5660fce89290da5dac0f01ad5c95f5f19072efd)

## 4. Authentication Concepts

Authentication is responsible for providing the `ClaimsPrincipal` for authorization to make permission decisions against. There are multiple authentication scheme approaches to select which authentication handler is responsible for generating the correct set of claims:
- [Authentication scheme](#41-authentication-scheme)
- The default authentication scheme, discussed in the next section.
- Directly set `HttpContext.User`.

There's no automatic probing of schemes. If the default scheme isn't specified, the scheme must be specified in the authorize attribute, otherwise, the following error is thrown:
> InvalidOperationException: No authenticationScheme was specified, and there was no DefaultAuthenticateScheme found. The default schemes can be set using either AddAuthentication(string defaultScheme) or AddAuthentication(Action<AuthenticationOptions> configureOptions).

### 4.1. Authentication Scheme

The [authentication scheme](https://github.com/lamkhai/asp.net-core-5/wiki/Limit-Identity-by-Scheme) can select which authentication handler is responsible for generating the correct set of claims.

An authentication scheme is a name that corresponds to:
- An authentication handler.
- Options for configuring that specific instance of the handler.

Schemes are useful as a mechanism for referring to the authentication, challenge, and forbid behaviors of the associated handler. For example, an authorization policy can use scheme names to specify which authentication scheme (or schemes) should be used to authenticate the user. When configuring authentication, it's common to specify the default authentication scheme. The default scheme is used unless a resource requests a specific scheme. It's also possible to:
- Specify different default schemes to use for authenticate, challenge, and forbid actions.
- Combine multiple schemes into one using [policy schemes](https://github.com/lamkhai/asp.net-core-5/wiki/Policy-Schemes).

### 4.2. Authentication Handler

- Is a type that implements the behavior of a scheme.
- Is derived from `IAuthenticationHandler` or `AuthenticationHandler<TOptions>`.
- Has the primary responsibility to authenticate users.

Based on the authentication scheme's configuration and the incoming request context, authentication handlers:
- Construct `AuthenticationTicket` objects representing the user's identity if authentication is successful.
- Return 'no result' or 'failure' if authentication is unsuccessful.
- Have methods for challenge and forbid actions for when users attempt to access resources:
  - They're unauthorized to access (forbid).
  - When they're unauthenticated (challenge).

### 4.3. `RemoteAuthenticationHandler<TOptions>` vs `AuthenticationHandler<TOptions>`

`RemoteAuthenticationHandler<TOptions>` is the class for authentication that requires a remote authentication step. When the remote authentication step is finished, the handler calls back to the `CallbackPath` set by the handler. The handler finishes the authentication step using the information passed to the `HandleRemoteAuthenticateAsync` callback path. [OAuth 2.0](https://github.com/lamkhai/asp.net-core-5/wiki#oauth-20) and [OIDC](https://github.com/lamkhai/asp.net-core-5/wiki#oidc) both use this pattern. JWT and cookies don't since they can directly use the bearer header and cookie to authenticate. The remotely hosted provider in this case:
- Is the authentication provider.
- Examples include [Google](https://github.com/lamkhai/asp.net-core-5/wiki/Google-Authentication), [Facebook](https://github.com/lamkhai/asp.net-core-5/wiki/Facebook-Authentication), [Microsoft](https://github.com/lamkhai/asp.net-core-5/wiki/Microsoft-Authentication), [Twitter](https://github.com/lamkhai/asp.net-core-5/wiki/Twitter-Authentication), and any other OIDC provider that handles authenticating users using the handlers mechanism.

### 4.4. Authenticate

An authentication scheme's authenticate action is responsible for constructing the user's identity based on request context. It returns an `AuthenticateResult` indicating whether authentication was successful and, if so, the user's identity in an authentication ticket. See `AuthenticateAsync`. Authenticate examples include:
- A cookie authentication scheme constructing the user's identity from cookies.
- A JWT bearer scheme deserializing and validating a JWT bearer token to construct the user's identity.

### 4.5. Challenge

An authentication challenge is invoked by Authorization when an unauthenticated user requests an endpoint that requires authentication. An authentication challenge is issued, for example, when an anonymous user requests a restricted resource or follows a login link. Authorization invokes a challenge using the specified authentication scheme(s), or the default if none is specified. See `ChallengeAsync`. Authentication challenge examples include:
- A cookie authentication scheme redirecting the user to a login page.
- A JWT bearer scheme returning a 401 result with a `www-authenticate: bearer` header.

A challenge action should let the user know what authentication mechanism to use to access the requested resource.

### 4.6. Forbid

An authentication scheme's forbid action is called by Authorization when an authenticated user attempts to access a resource they're not permitted to access. See `ForbidAsync`. Authentication forbid examples include:
- A cookie authentication scheme redirecting the user to a page indicating access was forbidden.
- A JWT bearer scheme returning a 403 result.
- A custom authentication scheme redirecting to a page where the user can request access to the resource.

A forbid action can let the user know:
- They're authenticated.
- They're not permitted to access the requested resource.

See the following links for differences between challenge and forbid:
- [Challenge and forbid with an operational resource handler.](https://github.com/lamkhai/asp.net-core-5/wiki/Resource-based-Authorization#challenge-and-forbid-with-an-operational-resource-handler)
- [Differences between challenge and forbid](https://github.com/lamkhai/asp.net-core-5/wiki/Create-a-Web-App-with-Authorization#differences-between-challenge-and-forbid).

## 5. Authentication Providers per Tenant

ASP.NET Core framework doesn't have a built-in solution for multi-tenant authentication. While it's possible for customers to write one, using the built-in features, we recommend customers to look into [Orchard Core Git](https://github.com/OrchardCMS/OrchardCore) for this purpose.

[Orchard Core](https://github.com/lamkhai/asp.net-core-5/wiki#orchard-core) is:
- An open-source modular and multi-tenant app framework built with ASP.NET Core.
- A content management system (CMS) built on top of that app framework.