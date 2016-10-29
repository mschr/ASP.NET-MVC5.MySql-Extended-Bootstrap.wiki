Welcome to the ASP.NET-MVC5.MySql-Extended-Bootstrap wiki!


## The less Simple Startup Project.

### Translation i18n resources
A lot of effort has been put into translating the aspnet identity models as well as the mvc5 included models and views.

### Backend area
There is an additional area, compared to the default mvc5 template, called admin. Includes controllers to handle users, their claims, system roles as well as application settings. 

As index of the Admin area is a dashboard, prepped for streaming log entries via websocket into it. Other bits may be fitted as needed. Look at the signalr hub page for plugging in this feature.

### Unity.Mvc
Unity Dependency injection has been prepared, so that you may register your services / repositories and what not. Then setup your controllers with constructparameters that are automatically injected from this registered bundle of components. 

      container
           .RegisterType<DbContext, IdentityDb>("identityDb")
           .RegisterType<DbContext, ApplicationDb>("appDb")
           .RegisterType<RoleStore<IdentityRoleIntPk, int, UserRoleIntPk>, ApplicationRoleStore>("roleStore")
           .RegisterType<UserStore<ApplicationUser, IdentityRoleIntPk, int, UserLoginIntPk, UserRoleIntPk, UserClaimIntPk>, ApplicationUserStore>("userStore")
           .RegisterType<UserManager<ApplicationUser, int>, ApplicationUserManager>("userManager")
           .RegisterType<RoleManager<IdentityRoleIntPk, int>, ApplicationRoleManager>("roleManager");

### MySql.Data.Entity.EF6
All Aspnet.Identity stuff (including owin signinmanager) have been extended so that they will use Integer's as primary keys instead of UUID's. This is due to the fact that keys are limited to 767 bytes on MySQL, which is too little to carry the keys defined for MSSQL.

Editing the DefaultConnection connectionString should suffice to set you off:

    <add name="DefaultConnection" 
         connectionString="Server=my.domain.com; Port=3306; Database=sampledb; Uid=user; Pwd=password"
         providerName="MySql.Data.MySqlClient" />

Another vital thing from default behaviors is, that the HistoryContext from System.Data.Entity.Migrations has been overridden. This enables the application to rename tablename (lowercase may be required) and shorten the keys. In addition, a custom MySqlMigrationScriptGenerator is setup to make sure any schemas are stripped. This would work out the box, however if any migration alters specific objects - the MySql.Data.Client seems to corrupt migrations. Thus we work with default schemas only (dbo) and apply the customization.

     # Notice these lines in the AppMigrations/IdentityMigrations Configuration classes
     SetHistoryContextFactory("MySql.Data.MySqlClient", HistoryContextFactory.Create);
     SetSqlGenerator("MySql.Data.MySqlClient", new MySqlMigrationScriptGenerator());

### Log4Net
Log4Net is setup to be able to redirect System.Diagnostic's Trace output into loggers. There is also an extension for ILog, that enables log.Trace calls

    <!-- Application setup for Trace hookup -->
    <add key="log4net.traceExtensionEnabled" value="true"/>
    <add key="log4net.redirectTraceToAppenders" value="false"/>
    <!-- Log4net configurations -->
    <add key="log4net.Config" value="log4net.config" />
    <add key="log4net.Config.Watch" value="True" />
    <add key="log4net.Internal.Debug" value="false"/>



## Enjoy 👍 💯 