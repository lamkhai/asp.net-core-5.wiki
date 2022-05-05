# Overview of ASP.NET Core authentication

Authentication is the process of determining a user's identity.<br>
Authorization is the process of determining whether a user has access to a resource. 

In ASP.NET Core, authentication is handled by the authentication service, `IAuthenticationService`, which is used by authentication `middleware`. The authentication service uses registered authentication handlers to complete authentication-related actions. Examples of authentication-related actions include:
- Authenticating a user.
- Responding when an unauthenticated user tries to access a restricted resource.

The registered authentication handlers and their configuration options are called "schemes".

Authentication schemes are specified by registering authentication services in `Startup.ConfigureServices`:
- By calling a scheme-specific extension method after a call to `AddAuthentication` (such as `AddJwtBearer` or `AddCookie`, for example). These extension methods use `AuthenticationBuilder.AddScheme` to register schemes with appropriate settings.
- Less commonly, by calling `AuthenticationBuilder.AddScheme` directly.

To register authentication services and handlers for cookie and JWT bearer authentication schemes, follow this [ConfigureServices-authentication-commit](https://github.com/lamkhai/asp.net-core-5/commit/1933d7f769025392ed3d7825dac36bfe62764431#diff-dff77120b1d8c31bbe0d685b8651920f32578360b6e978963ed6cd6b3db59987R23).<br>
The `AddAuthentication` parameter `JwtBearerDefaults.AuthenticationScheme` is the name of the scheme to use by default when a specific scheme isn't requested.

If multiple schemes are used, authorization policies (or authorization attributes) can `specify the authentication scheme (or schemes)` they depend on to authenticate the user. In the [ConfigureServices-authentication-commit](https://github.com/lamkhai/asp.net-core-5/commit/1933d7f769025392ed3d7825dac36bfe62764431#diff-dff77120b1d8c31bbe0d685b8651920f32578360b6e978963ed6cd6b3db59987R23), the cookie authentication scheme could be used by specifying its name (`CookieAuthenticationDefaults.AuthenticationScheme` by default, though a different name could be provided when calling `AddCookie`).