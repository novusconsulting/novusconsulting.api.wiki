## What is NovusConsulting.Api?

**NovusConsulting.Api** is a C# .NET Core class library. It is an implementation of API for the
**NovusConsulting.Data** library utilizing REST, MVC, Cookie and Bearer Authentication. It contains the
following types:

* **NovusConsulting.Api.Controllers**
  * NovusConsulting.Api.Controllers.ColumnController
  * NovusConsulting.Api.Controllers.EtlController
  * NovusConsulting.Api.Controllers.EtlExtractionController
  * NovusConsulting.Api.Controllers.EtlFileController
  * NovusConsulting.Api.Controllers.EtlMappingRuleController
  * NovusConsulting.Api.Controllers.EtlProcessController
  * NovusConsulting.Api.Controllers.EtlProcessTransactionController
  * NovusConsulting.Api.Controllers.EtlProcessWorkflowController
  * NovusConsulting.Api.Controllers.EtlTransformationController
  * NovusConsulting.Api.Controllers.OperationController
  * NovusConsulting.Api.Controllers.PrivilegeController
  * NovusConsulting.Api.Controllers.ReportController
  * NovusConsulting.Api.Controllers.RoleController
  * NovusConsulting.Api.Controllers.SchemaController
  * NovusConsulting.Api.Controllers.TableController
  * NovusConsulting.Api.Controllers.UserController
  * NovusConsulting.Api.Controllers.UserLogController
  * NovusConsulting.Api.Controllers.UserRoleController
  * NovusConsulting.Api.Controllers.UserSessionController
* **NovusConsulting.Api.ViewModels**
  * NovusConsulting.Api.ViewModels.LayoutViewModel
  * NovusConsulting.Api.ViewModels.LoginViewModel
* NovusConsulting.Api.BaseAccountController
* NovusConsulting.Api.BaseController
* NovusConsulting.Api.BaseTokenController
* NovusConsulting.Api.GenericController

## Where can I get NovusConsulting.Api?
You can get it via nuget at https://www.nuget.org/packages/NovusConsulting.Api/

## How do I use NovusConsulting.Api?
### Extending the base controller with your own implementation
```cs
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Caching.Memory;
using Microsoft.Extensions.Configuration;
using NovusConsulting.Data;

namespace Test.Api.Controllers
{
    public class BaseController : NovusConsulting.Api.BaseController
    {
        public BaseController(IApplicationLifetime applicationLifetime, IMemoryCache memoryCache, IConfiguration configuration, IDataLayer dataLayer, IEtlLayer etlLayer)
            : base(applicationLifetime, memoryCache, configuration, dataLayer, etlLayer) { }

        protected IActionResult Unauthorized()
        {
            return RedirectToAction("Unauthorized", "Account");
        }
    }
}
```
### Extending the account controller with your own implementation
```cs
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Caching.Memory;
using Microsoft.Extensions.Configuration;
using NovusConsulting.Api.ViewModels;
using NovusConsulting.Data;
using NovusConsulting.Data.Entities;
using NovusConsulting.Data.Helpers;
using NovusConsulting.Data.Models;
using System;

namespace Test.Api.Controllers
{
    public class AccountController : NovusConsulting.Api.BaseAccountController
    {
        public AccountController(IApplicationLifetime applicationLifetime, IMemoryCache memoryCache, IConfiguration configuration, IDataLayer dataLayer, IEtlLayer etlLayer)
            : base(applicationLifetime, memoryCache, configuration, dataLayer, etlLayer) { }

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
        public IActionResult Profile() { return View(base.GetLayoutViewModel()); }

        [Authorize(AuthenticationSchemes = CookieAuthenticationDefaults.AuthenticationScheme)]
        [HttpPost]
        public IActionResult Profile([FromBody] ProfileModel model)
        {
            try
            {
                var user = base.GetByIdWithChildren<User>(base.GetUserId());
                user.Name = model.Name;
                user.Surname = model.Surname;
                user.Email = model.Email;
                user.Password = Utilities.GetSHA256(model.Password);
                base.Update<User>(user.Id, user);
                return StatusCode(200);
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

        [Authorize(AuthenticationSchemes = CookieAuthenticationDefaults.AuthenticationScheme)]
        [HttpPost]
        public IActionResult Logout()
        {
            base.LogoutBase();
            return RedirectToAction("Index", "Home");
        }
    }
}
```
### Extending the token controller with your own implementation
```cs
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Caching.Memory;
using Microsoft.Extensions.Configuration;
using NovusConsulting.Data;
using NovusConsulting.Data.Models;
using System;

namespace Test.Api.Controllers
{
    [Produces("application/json")]
    [Route("api/v1/[controller]")]
    [ApiExplorerSettings(GroupName = "v1")]
    [Area("v1")]
    public class TokenController : NovusConsulting.Api.BaseTokenController
    {
        public TokenController(IApplicationLifetime applicationLifetime, IMemoryCache memoryCache, IConfiguration configuration, IDataLayer dataLayer, IEtlLayer etlLayer)
            : base(applicationLifetime, memoryCache, configuration, dataLayer, etlLayer) { }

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
}
```
### Extending the generic controller with your own implementation
```cs
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Caching.Memory;
using Microsoft.Extensions.Configuration;
using NovusConsulting.Api;
using NovusConsulting.Data;
using NovusConsulting.Data.Models;
using System.Collections.Generic;
using Test.Api.Data.Entities;

namespace Test.Api.Controllers
{
    [Authorize(AuthenticationSchemes = CookieAuthenticationDefaults.AuthenticationScheme + "," + JwtBearerDefaults.AuthenticationScheme)]
    [Produces("application/json")]
    [Route("api/v1/[controller]")]
    [ApiExplorerSettings(GroupName = "v1")]
    [Area("v1")]
    public class PersonController : GenericController<Person>
    {
        public PersonController(IApplicationLifetime applicationLifetime, IMemoryCache memoryCache, IConfiguration configuration, IDataLayer dataLayer, IEtlLayer etlLayer)
            : base(applicationLifetime, memoryCache, configuration, dataLayer, etlLayer) { }

        /// <summary>
        /// POST
        /// </summary>
        /// <param name="entity"></param>
        /// <response code="200">Returns the entity</response>        
        /// <response code="400">If the request is not valid</response>
        /// <response code="401">If the user is not authenticated or authorized</response>
        /// <response code="500">If there is an internal server error</response>        
        [HttpPost]
        [ProducesResponseType(typeof(Person), 200)]
        [ProducesResponseType(typeof(BadRequestResponseModel), 400)]
        [ProducesResponseType(typeof(void), 401)]
        [ProducesResponseType(typeof(InternalServerErrorResponseModel), 500)]
        public IActionResult Post([FromBody] Person entity) { return base.PostBase(entity); }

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
        [ProducesResponseType(typeof(Person), 200)]
        [ProducesResponseType(typeof(BadRequestResponseModel), 400)]
        [ProducesResponseType(typeof(void), 401)]
        [ProducesResponseType(typeof(InternalServerErrorResponseModel), 500)]
        public IActionResult Put([FromRoute] int id, [FromBody] Person entity) { return base.PutBase(id, entity); }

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
        [ProducesResponseType(typeof(PagedResultModel<Person>), 200)]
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
        [ProducesResponseType(typeof(Person), 200)]
        [ProducesResponseType(typeof(BadRequestResponseModel), 400)]
        [ProducesResponseType(typeof(void), 401)]
        [ProducesResponseType(typeof(InternalServerErrorResponseModel), 500)]
        public IActionResult Get([FromRoute] int id, [FromQuery] List<string> fields) { return base.GetBase(id, fields); }
    }
}
```