**User Secrets** 

Your first step is to enable User Secrets in your project. To do this, follow these steps:

- Right click on your project
- Select “Manage User Secrets”

**This file is NOT stored in your local repo. In fact (depending on your local environment) it is located at**

%APPDATA%\microsoft\UserSecrets\<userSecretsId>\secrets.json.

Next, you need to open your .csproj file. To do this follow these steps:

- Right click on your project and select “Edit xxx.csproj file” (the xxx will be the name of your project)


**Accessing the user secrets from within your controllers**

Replace the default with this in your start up constructor. 

public IConfiguration Configuration { get; }

public Startup(IConfiguration configuration)
{
    var builder = new ConfigurationBuilder().AddEnvironmentVariables();
    builder.AddUserSecrets<Startup>();
    Configuration = builder.Build();
}



