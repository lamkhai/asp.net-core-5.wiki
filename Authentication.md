### 4.1. Authentication Scheme

The [authentication scheme](https://github.com/lamkhai/asp.net-core-5/wiki/Limit-Identity-by-Scheme) can select which authentication handler is responsible for generating the correct set of claims.

An authentication scheme is a name that corresponds to:
- An authentication handler.
- Options for configuring that specific instance of the handler.

Schemes are useful as a mechanism for referring to the authentication, challenge, and forbid behaviors of the associated handler. For example, an authorization policy can use scheme names to specify which authentication scheme (or schemes) should be used to authenticate the user. When configuring authentication, it's common to specify the default authentication scheme. The default scheme is used unless a resource requests a specific scheme. It's also possible to:
- Specify different default schemes to use for authenticate, challenge, and forbid actions.
- Combine multiple schemes into one using [policy schemes](https://github.com/lamkhai/asp.net-core-5/wiki/Policy-Schemes).