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
### Extending the account controller with your own implementation
```cs
    public class AccountController : BaseAccountController
    {
        public AccountController(IConfiguration configuration, IDataLayer dataLayer) : base(configuration, dataLayer) { }

        public IActionResult Login()
        {
            var viewModel = new LoginViewModel();
            viewModel.Message = "";
            viewModel.Localization = _dataLayer.GetConfiguration().Localization;
            return View(viewModel);
        }

        [HttpPost]
        public IActionResult Login(LoginModel model)
        {
            var response = base.LoginBase(model);
            if (response.Success) { return RedirectToAction("Index", "Home"); }
            else
            {
                var viewModel = new LoginViewModel();
                viewModel.Message = "Invalid login attempt.";
                viewModel.Localization = _dataLayer.GetConfiguration().Localization;
                return View(viewModel);
            }
        }

        public IActionResult Unauthorized() { return View(); }

        public IActionResult InternalServerError() { return View(); }

        [Authorize(AuthenticationSchemes = CookieAuthenticationDefaults.AuthenticationScheme)]
        [HttpPost]
        public IActionResult Logout()
        {
            base.LogoutBase();
            return RedirectToAction("Index", "Home");
        }
    }
```