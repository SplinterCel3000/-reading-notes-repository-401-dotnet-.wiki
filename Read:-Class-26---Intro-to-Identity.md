**Introduction to Identity on ASP.NET Core**

- ASP.NET Core Identity is a membership system that adds login functionality to ASP.NET Core apps
- Users can create an account with the login information stored in Identity or they can use an external login provider
- Identity can be configured using a SQL Server database to store user names, passwords, and profile data. Alternatively, another persistent store can be used, for example, Azure Table Storage.

**AddDefaultIdentity and AddIdentity**
 - AddDefaultIdentity was introduced in ASP.NET Core 2.1. Calling AddDefaultIdentity is similar to calling the following:

      - AddIdentity
      - AddDefaultUI
      - AddDefaultTokenProviders

**Create a Web app with authentication**

Visual Studio 
- Select File > New > Project.
- Select ASP.NET Core Web Application. Name the project WebApp1 to have the same namespace as the project download. Click OK.
- Select an ASP.NET Core Web Application, then select Change Authentication.
- Select Individual User Accounts and click OK.


.NET Core CLI 
- dotnet new webapp --auth Individual -o WebApp1

**Applying Migrations** 

Visual Studio 
- Update-Database

.NET Core CLI 
- dotnet ef database update


