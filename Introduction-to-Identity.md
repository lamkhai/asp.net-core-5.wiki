## Table of Contents

- [Overview](#1-overview)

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