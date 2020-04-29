**Facebook, Google, and external provider authentication in ASP.NET Core**

- Enabling users to sign in with their existing credentials:

    - Is convenient for the users.
    - Shifts many of the complexities of managing the sign-in process onto a third party.


**Making a new project**
- Create a new project.
- Select ASP.NET Core Web Application and Next.
- Provide a Project name and confirm or change the Location. Select Create.
- Select the latest version of ASP.NET Core in the drop-down (ASP.NET Core {X.Y}), and then select Web Application.
- Under Authentication, select Change and set the authentication to Individual User Accounts. Select OK.
- In the Create a new ASP.NET Core Web Application window, select Create.


**Apply the Migrations** 
- Run the app and select the Register link.
- Enter the email and password for the new account, and then select Register.
- Follow the instructions to apply migrations.

**Authentication providers**
You can chain them together. 
services.AddAuthentication()
    .AddMicrosoftAccount(microsoftOptions => { ... })
    .AddGoogle(googleOptions => { ... })
    .AddTwitter(twitterOptions => { ... })
    .AddFacebook(facebookOptions => { ... });
