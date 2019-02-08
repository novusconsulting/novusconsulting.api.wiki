## What is NovusConsulting.Api?

**NovusConsulting.Api** is a C# .NET Core class library. It is an implementation of API for the
**NovusConsulting.Data** library utilizing REST, MVC, Cookie and Bearer Authentication.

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
using NovusConsulting.Data.Models;
using Test.Api.Data.Entities;
using Test.Api.Models;
using System.Linq;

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

        protected override AdministrationSchemaModel BuildCache()
        {
            var baseModel = base.BuildCache();
            var model = new DatabaseModel();
            foreach (var item in baseModel.Data) { model.Data.Add(item.Key, item.Value); }
            model.Data.Add(typeof(Department), _dataLayer.GetRepository<Department>().GetAll().ToList<BaseEntity>());
            model.Data.Add(typeof(Email), _dataLayer.GetRepository<Email>().GetAll().ToList<BaseEntity>());
            model.Data.Add(typeof(Employee), _dataLayer.GetRepository<Employee>().GetAll().ToList<BaseEntity>());
            model.Data.Add(typeof(EmployeeCheckin), _dataLayer.GetRepository<EmployeeCheckin>().GetAll().ToList<BaseEntity>());
            model.Data.Add(typeof(SmtpClient), _dataLayer.GetRepository<SmtpClient>().GetAll().ToList<BaseEntity>());
            return model;
        }

        protected override E GetByIdWithChildren<E>(int id)
        {
            if (_dataLayer.GetConfiguration().UseMemoryCache)
            {
                if (typeof(E) == typeof(Department))
                {
                    var entity = this.GetCache().Data[typeof(Department)].Cast<Department>().AsQueryable().SingleOrDefault(x => x.Id == id);
                    if (entity != null) { entity.EmployeeCollection = this.GetAll<Employee>().Where(x => x.DepartmentId == entity.Id).ToList(); }
                    return entity as E;
                }
                else if (typeof(E) == typeof(Employee))
                {
                    var entity = this.GetCache().Data[typeof(Employee)].Cast<Employee>().AsQueryable().SingleOrDefault(x => x.Id == id);
                    if (entity != null) { entity.EmployeeCheckinCollection = this.GetAll<EmployeeCheckin>().Where(x => x.EmployeeId == entity.Id).ToList(); }
                    return entity as E;
                }
                else { return base.GetByIdWithChildren<E>(id) as E; }
            }
            else { return _dataLayer.GetRepository<E>().GetByIdWithChildren(id); }
        }
    }
}
```
### Implementing the account controller
```cs
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Configuration;
using System;
using NovusConsulting.Data;
using NovusConsulting.Api.ViewModels;
using NovusConsulting.Data.Models;
using NovusConsulting.Data.Entities;
using Microsoft.Extensions.Caching.Memory;
using NovusConsulting.Data.Helpers;
using Microsoft.AspNetCore.Hosting;

namespace Test.Api.Controllers
{
    public class AccountController : Test.Api.Controllers.BaseController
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
### Implementing the token controller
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
    public class TokenController : Test.Api.Controllers.BaseController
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
### Implementing the CRUD controller
```cs
using System;
using System.Collections.Generic;
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Caching.Memory;
using Microsoft.Extensions.Configuration;
using NovusConsulting.Data;
using NovusConsulting.Data.Models;
using Test.Api.Data.Entities;

namespace Test.Api.Controllers
{
    [Authorize(AuthenticationSchemes = CookieAuthenticationDefaults.AuthenticationScheme + "," + JwtBearerDefaults.AuthenticationScheme)]
    [Produces("application/json")]
    [Route("api/v1/[controller]")]
    [ApiExplorerSettings(GroupName = "v1")]
    [Area("v1")]
    public class EmployeeController : Test.Api.Controllers.BaseController
    {
        public EmployeeController(IApplicationLifetime applicationLifetime, IMemoryCache memoryCache, IConfiguration configuration, IDataLayer dataLayer, IEtlLayer etlLayer)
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
        [ProducesResponseType(typeof(Employee), 200)]
        [ProducesResponseType(typeof(BadRequestResponseModel), 400)]
        [ProducesResponseType(typeof(void), 401)]
        [ProducesResponseType(typeof(InternalServerErrorResponseModel), 500)]
        public IActionResult Post([FromBody] Employee entity) { return base.PostBase<Employee>(entity); }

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
        [ProducesResponseType(typeof(Employee), 200)]
        [ProducesResponseType(typeof(BadRequestResponseModel), 400)]
        [ProducesResponseType(typeof(void), 401)]
        [ProducesResponseType(typeof(InternalServerErrorResponseModel), 500)]
        public IActionResult Put([FromRoute] int id, [FromBody] Employee entity) { return base.PutBase<Employee>(id, entity); }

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
        public IActionResult Delete([FromRoute] int id) { return base.DeleteBase<Employee>(id); }

        /// <summary>
        /// GET
        /// </summary>
        /// <param name="model"></param>
        /// <response code="200">Returns the paged list of entities</response>        
        /// <response code="400">If the request is not valid</response>
        /// <response code="401">If the user is not authenticated or authorized</response>
        /// <response code="500">If there is an internal server error</response>        
        [HttpGet]
        [ProducesResponseType(typeof(PagedResultModel<Employee>), 200)]
        [ProducesResponseType(typeof(BadRequestResponseModel), 400)]
        [ProducesResponseType(typeof(void), 401)]
        [ProducesResponseType(typeof(InternalServerErrorResponseModel), 500)]
        public IActionResult Get([FromQuery] GetModel model) { return base.GetBase<Employee>(model); }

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
        [ProducesResponseType(typeof(Employee), 200)]
        [ProducesResponseType(typeof(BadRequestResponseModel), 400)]
        [ProducesResponseType(typeof(void), 401)]
        [ProducesResponseType(typeof(InternalServerErrorResponseModel), 500)]
        public IActionResult Get([FromRoute] int id, [FromQuery] List<string> fields) { return base.GetBase<Employee>(id, fields); }
    }
}
```