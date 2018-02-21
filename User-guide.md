Welcome to the EFCore.Repository wiki!

This project is available as a Nuget package. The idea is to provide an abstraction to Entity Framework Core by the use of generic methods with overloads.

HOW TO
 
In the `ConfigureServices` method in the `Startup` class, you can inject your `AppDbContext` and `EFCore.Repository.IRepository` with a single line of code.



```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddRepositoryWithDbContext<AppDbContext>(builder =>
    {
        builder.UseSqlServer(Configuration.GetConnectionString("DefaultConnection"));
    });

    services.AddMvc();
}
```

Now when the `AppDbContext` is injected together with the 'IRepository', we can provide the interface into any constructor in the application.

!#3
