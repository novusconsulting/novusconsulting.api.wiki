## What is NovusConsulting.Api?

**NovusConsulting.Api** is a C# .NET Core class library. It contains the following types:

* ColumnController
* EtlController
* EtlExtractionController
* EtlFileController
* EtlMappingRuleController
* EtlProcessController
* EtlProcessTransactionController
* EtlProcessWorkflowController
* EtlTransformationController
* OperationController
* PrivilegeController
* ReportController
* RoleController
* SchemaController
* TableController
* UserController
* UserLogController
* UserRoleController
* UserSessionController
* LayoutViewModel
* LoginViewModel
* BaseAccountController
* BaseController
* BaseTokenController
* GenericController

## Where can I get NovusConsulting.Api?
You can get it via nuget at https://www.nuget.org/packages/NovusConsulting.Api/

## How do I use NovusConsulting.Api?
### Extending the base controller with your own implementation
```cs
    public class ApplicationDbContext : NovusConsulting.Data.SqlServer.V1.ApplicationDbContext
    {
        public ApplicationDbContext(string connectionString) : base(connectionString)
        {
            _connectionString = connectionString;
        }
        public DbSet<Contact> Contact { get; set; }
        protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
        {
            optionsBuilder.UseSqlServer(_connectionString);
        }
        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            modelBuilder.ApplyConfiguration(new ContactConfiguration());
            base.OnModelCreating(modelBuilder);
        }
    }
```