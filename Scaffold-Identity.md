## Table of Contents

- [Overview](#1-overview)
- [Scaffold Identity into an empty project](#2-scaffold-identity-into-an-empty-project)

## 1. Overview

ASP.NET Core provides [ASP.NET Core Identity](https://github.com/lamkhai/asp.net-core-5/wiki/Introduction-to-Identity) as a `Razor Class Library`. Applications that include Identity can apply the scaffolder to selectively add the source code contained in the Identity Razor Class Library (RCL). You might want to generate source code so you can modify the code and change the behavior. For example, you could instruct the scaffolder to generate the code used in registration. Generated code takes cover the same code in the Identity RCL.

Services are required when using [Two Factor Authentication](https://github.com/lamkhai/asp.net-core-5/wiki/Enable-QR-code-generation-in-Identity), [Account confirmation and password recovery](https://github.com/lamkhai/asp.net-core-5/wiki/Account-confirmation-and-password-recovery), and other security features with Identity. Services or service stubs aren't generated when scaffolding Identity. Services to enable these features must be added manually.

When scaffolding Identity with a new data context into a project with existing individual accounts:
- In `Startup.ConfigureServices`, [remove the calls](https://github.com/lamkhai/asp.net-core-5/commit/3bccc091f3ff95789d8cf22924bc42f096410ce6) to:
  - `AddDbContext`
  - `AddDefaultIdentity`

These calls are duplicated in Areas/Identity/IdentityHostingStartup.cs

Typically, apps that were created with individual accounts should not create a new data context.

## 2. Scaffold Identity into an empty project