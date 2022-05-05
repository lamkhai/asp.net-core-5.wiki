# ASP.NET Core security topics

ASP.NET Core enables developers to configure and manage security. The following list provides links to security topics:
- [Authentication](https://github.com/lamkhai/asp.net-core-5/wiki/Authentication)
- [Authorization](https://github.com/lamkhai/asp.net-core-5/wiki/Authorization)
- [Data Protection](https://github.com/lamkhai/asp.net-core-5/wiki/Data-Protection)
- [HTTPS Enforcement](https://github.com/lamkhai/asp.net-core-5/wiki/Enforce-HTTPS)
- [Safe storage of app secrets in development](https://github.com/lamkhai/asp.net-core-5/wiki/Safe-storage-of-app-secrets-in-development)
- [XSRF/CSRF Prevention](https://github.com/lamkhai/asp.net-core-5/wiki/XSRF-CSRF-Prevention)
- [Cross Origin Resource Sharing (CORS)](https://github.com/lamkhai/asp.net-core-5/wiki/Enable-Cross-Origin-Requests-(CORS))
- [Cross-Site Scripting (XSS) attacks](https://github.com/lamkhai/asp.net-core-5/wiki/Cross-Site-Scripting-(XSS)-attacks)

These security features allow you to build robust and secure ASP.NET Core apps.

## Table of Contents

- [Security features](#security-features)
- [Authentication vs. Authorization](#authentication-vs-authorization)
- [Common Vulnerabilities in software](#common-vulnerabilities-in-software)

### Security features

ASP.NET Core provides many tools and libraries to secure ASP.NET Core apps, such as:
- Built-in identity providers
- Third-party identity services, such as:
  - Facebook
  - Twitter
  - LinkedIn.

ASP.NET Core provides several approaches to store app secrets.

### Authentication vs. Authorization

Authentication is a process in which a user provides credentials that are then compared to those stored in a/an:
- Operating system
- Server
- Database
- App
- Resource. 

If they match, users authenticate successfully, and can then perform actions that they're authorized for, during an authorization process. The authorization refers to the process that determines what a user is allowed to do.

### Common Vulnerabilities in software

ASP.NET Core and EF contain features that help you secure your apps and prevent security breaches. The following list of links takes you to documentation detailing techniques to avoid the most common security vulnerabilities in web apps:
- [Cross-Site Scripting (XSS) attacks](https://github.com/lamkhai/asp.net-core-5/wiki/Cross-Site-Scripting-(XSS)-attacks)
- `SQL injection attacks`
- [Cross-Site Request Forgery (XSRF/CSRF) attacks](https://github.com/lamkhai/asp.net-core-5/wiki/XSRF-CSRF-Prevention)
- [Open redirect attacks](https://github.com/lamkhai/asp.net-core-5/wiki/Open-redirect-attacks)