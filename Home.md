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
    public class BaseController : NovusConsulting.Api.V1.BaseController
    {
        public BaseController(IConfiguration configuration, IDataLayer dataLayer) : base(configuration, dataLayer) { }

        protected IActionResult Unauthorized()
        {
            return RedirectToAction("Unauthorized", "Account");
        }
    }
```