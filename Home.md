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
### Extending the token controller with your own implementation
```cs
    [Produces("application/json")]
    [Route("api/v1/[controller]")]
    [ApiExplorerSettings(GroupName = "v1")]
    [Area("v1")]
    public class TokenController : BaseTokenController
    {
        public TokenController(IConfiguration configuration, IDataLayer dataLayer) : base(configuration, dataLayer) { }

        /// <summary>
        /// Generates a token
        /// </summary>
        /// <param name="model"></param>
        /// <response code="200">Returns the generated token</response>
        /// <response code="400">If the request is not valid</response>
        /// <response code="500">If there is an internal server error</response>
        [HttpPost]
        [ProducesResponseType(typeof(LoginResponseModel), 200)]
        [ProducesResponseType(typeof(InternalServerErrorResponseModel), 500)]
        public IActionResult Post([FromBody] LoginModel model)
        {
            try
            {
                var response = base.TokenBase(model);
                return StatusCode(200, response);
            }
            catch (Exception exception)
            {
                var errorResponse = new InternalServerErrorResponseModel();
                errorResponse.LogId = Guid.NewGuid().ToString();
                errorResponse.Message = exception.Message;
                errorResponse.StackTrace = exception.StackTrace;
                return StatusCode(500, errorResponse);
            }
        }
    }
```
### Extending the generic controller with your own implementation
```cs
    [Authorize(AuthenticationSchemes = CookieAuthenticationDefaults.AuthenticationScheme + "," + JwtBearerDefaults.AuthenticationScheme)]
    [Produces("application/json")]
    [Route("api/v1/[controller]")]
    [ApiExplorerSettings(GroupName = "v1")]
    [Area("v1")]
    public class ContactController : GenericController<Contact>
    {
        public ContactController(IConfiguration configuration, IDataLayer dataLayer) : base(configuration, dataLayer) { }
        
        /// <summary>
        /// POST
        /// </summary>
        /// <param name="entity"></param>
        /// <response code="200">Returns the entity</response>
        /// <response code="400">If the request is not valid</response>
        /// <response code="401">If the user is not authenticated or authorized</response>
        /// <response code="500">If there is an internal server error</response>
        [HttpPost]
        [ProducesResponseType(typeof(Contact), 200)]
        [ProducesResponseType(typeof(BadRequestResponseModel), 400)]
        [ProducesResponseType(typeof(void), 401)]
        [ProducesResponseType(typeof(InternalServerErrorResponseModel), 500)]
        public IActionResult Post([FromBody] Contact entity) { return base.PostBase(entity); }

        /// <summary>
        /// PUT
        /// </summary>
        /// <param name="id"></param>
        /// <param name="entity"></param>
        /// <response code="200">Returns the entity</response>
        /// <response code="400">If the request is not valid</response>
        /// <response code="401">If the user is not authenticated or authorized</response>
        /// <response code="500">If there is an internal server error</response>
        [HttpPut("{id}")]
        [ProducesResponseType(typeof(Contact), 200)]
        [ProducesResponseType(typeof(BadRequestResponseModel), 400)]
        [ProducesResponseType(typeof(void), 401)]
        [ProducesResponseType(typeof(InternalServerErrorResponseModel), 500)]
        public IActionResult Put([FromRoute] int id, [FromBody] Contact entity) { return base.PutBase(id, entity); }
        
        /// <summary>
        /// DELETE
        /// </summary>
        /// <param name="id"></param>
        /// <response code="200">Returns the successful response</response>
        /// <response code="400">If the request is not valid</response>
        /// <response code="401">If the user is not authenticated or authorized</response>
        /// <response code="500">If there is an internal server error</response>
        [HttpDelete("{id}")]
        [ProducesResponseType(typeof(void), 200)]
        [ProducesResponseType(typeof(BadRequestResponseModel), 400)]
        [ProducesResponseType(typeof(void), 401)]
        [ProducesResponseType(typeof(InternalServerErrorResponseModel), 500)]
        public IActionResult Delete([FromRoute] int id) { return base.DeleteBase(id); }
        
        /// <summary>
        /// GET
        /// </summary>
        /// <param name="model"></param>
        /// <response code="200">Returns the paged list of entities</response>
        /// <response code="400">If the request is not valid</response>
        /// <response code="401">If the user is not authenticated or authorized</response>
        /// <response code="500">If there is an internal server error</response>
        [HttpGet]
        [ProducesResponseType(typeof(PagedResultModel<Contact>), 200)]
        [ProducesResponseType(typeof(BadRequestResponseModel), 400)]
        [ProducesResponseType(typeof(void), 401)]
        [ProducesResponseType(typeof(InternalServerErrorResponseModel), 500)]
        public IActionResult Get([FromQuery] GetModel model) { return base.GetBase(model); }

        /// <summary>
        /// GET
        /// </summary>
        /// <param name="id"></param>
        /// <param name="fields"></param>
        /// <response code="200">Returns the entity</response>
        /// <response code="400">If the request is not valid</response>
        /// <response code="401">If the user is not authenticated or authorized</response>
        /// <response code="500">If there is an internal server error</response>
        [HttpGet("{id}")]
        [ProducesResponseType(typeof(Contact), 200)]
        [ProducesResponseType(typeof(BadRequestResponseModel), 400)]
        [ProducesResponseType(typeof(void), 401)]
        [ProducesResponseType(typeof(InternalServerErrorResponseModel), 500)]
        public IActionResult Get([FromRoute] int id, [FromQuery] List<string> fields) { return base.GetBase(id, fields); }
    }
```