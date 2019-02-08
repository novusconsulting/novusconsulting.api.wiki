## What is NovusConsulting.Api?

**NovusConsulting.Api** is a C# .NET Core class library. It is an implementation of API for the
**NovusConsulting.Data** library utilizing REST, MVC, Cookie and Bearer Authentication.

## Where can I get NovusConsulting.Api?
You can get it via nuget at https://www.nuget.org/packages/NovusConsulting.Api/

## How do I use NovusConsulting.Api?
### Application settings
```json
{
  "JwtKey": "test",
  "JwtIssuer": "http://localhost:5000/",
  "MasterConnectionString": "Persist Security Info=False;Trusted_Connection=True;Database=master;Server=localhost;MultipleActiveResultSets=true;",
  "EntityFrameworkConnectionString": "Server=localhost;Database=Test;Trusted_Connection=True;MultipleActiveResultSets=true;",
  "SqlConnectionString": "Persist Security Info=False;Trusted_Connection=True;Database=Test;Server=localhost;MultipleActiveResultSets=true;",
  "FilePath": "C:\\test\\files\\",
  "Olap": "http://localhost/olap/msmdpump.dll",
  "Processor": "http://localhost/processor/api/v1/process",
  "Localization": "/locales/__lng__.json",
  "UseProxy": "False",
  "ProxyUrl": "http://www.proxy.com",
  "GeneratePostLogs": "True",
  "GeneratePutLogs": "True",
  "GenerateDeleteLogs": "True",
  "GenerateGetLogs": "False",
  "AdministrationSchema": "Test",
  "UseMemoryCache": "True",
  "MemoryCacheDuration": "31557600",
  "FlexmonsterLicenceKey": "Test"
}
```
### Application startup
```cs
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http.Features;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Cors.Internal;
using Microsoft.AspNetCore.ResponseCompression;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.IdentityModel.Tokens;
using Swashbuckle.AspNetCore.Swagger;
using System;
using System.Collections.Generic;
using System.IO;
using System.Reflection;
using System.Text;

namespace Test.Api
{
    public class Startup
    {
        public Startup(IConfiguration configuration, IHostingEnvironment hostingEnvironment)
        {
            Configuration = configuration;
            HostingEnvironment = hostingEnvironment;
        }

        public IConfiguration Configuration { get; }
        public IHostingEnvironment HostingEnvironment { get; set; }

        // This method gets called by the runtime. Use this method to add services to the container.
        public void ConfigureServices(IServiceCollection services)
        {
            //Configuration model
            var configuration = new NovusConsulting.Data.Models.ConfigurationModel()
            {
                JwtKey = Configuration["JwtKey"],
                JwtIssuer = Configuration["JwtIssuer"],
                MasterConnectionString = Configuration["MasterConnectionString"],
                EntityFrameworkConnectionString = Configuration["EntityFrameworkConnectionString"],
                SqlConnectionString = Configuration["SqlConnectionString"],
                FilePath = Path.Combine(HostingEnvironment.WebRootPath, "files") + @"\",
                Olap = Configuration["Olap"],
                Processor = Configuration["Processor"],
                Localization = Configuration["Localization"],
                UseProxy = Convert.ToBoolean(Configuration["UseProxy"]),
                ProxyUrl = Configuration["ProxyUrl"],
                GeneratePostLogs = Convert.ToBoolean(Configuration["GeneratePostLogs"]),
                GeneratePutLogs = Convert.ToBoolean(Configuration["GeneratePutLogs"]),
                GenerateDeleteLogs = Convert.ToBoolean(Configuration["GenerateDeleteLogs"]),
                GenerateGetLogs = Convert.ToBoolean(Configuration["GenerateGetLogs"]),
                AdministrationSchema = Configuration["AdministrationSchema"],
                UseMemoryCache = Convert.ToBoolean(Configuration["UseMemoryCache"]),
                MemoryCacheDuration = Convert.ToInt32(Configuration["MemoryCacheDuration"]),
                FlexmonsterLicenceKey = Configuration["FlexmonsterLicenceKey"]
            };
            //Data layer configuration
            services.AddScoped<NovusConsulting.Data.IDataLayer>(implementation => new Test.Api.Data.DataLayer(new Test.Api.Data.ApplicationDbContext(configuration.EntityFrameworkConnectionString), configuration));
            //ETL layer configuration
            services.AddScoped<NovusConsulting.Data.IEtlLayer>(implementation => new Test.Api.Data.EtlLayer(new Test.Api.Data.DataLayer(new Test.Api.Data.ApplicationDbContext(configuration.EntityFrameworkConnectionString), configuration)));
            //MVC and json camelcase configuration
            services.AddMvc()
                .AddJsonOptions(options =>
                {
                    options.SerializerSettings.ContractResolver = new Newtonsoft.Json.Serialization.DefaultContractResolver();
                    options.SerializerSettings.DateFormatString = "dd/MM/yyyy HH:mm:ss";
                    options.SerializerSettings.ReferenceLoopHandling = Newtonsoft.Json.ReferenceLoopHandling.Ignore;
                    options.SerializerSettings.Converters.Add(new Newtonsoft.Json.Converters.StringEnumConverter()); //https://gist.github.com/regisdiogo/27f62ef83a804668eb0d9d0f63989e3e
                });
            //https://www.devexpress.com/Support/Center/Question/Details/T537131/fileuploader-causes-the-multipart-body-length-limit-16384-exceeded-error-in-an-asp-net
            services.Configure<FormOptions>(x =>
            {
                x.ValueLengthLimit = int.MaxValue;
                x.MultipartBodyLengthLimit = long.MaxValue;
                x.MemoryBufferThreshold = int.MaxValue;
            });
            //Swagger configuration
            services.AddSwaggerGen(c =>
            {
                c.SwaggerDoc("v1", new Info
                {
                    Version = "v1",
                    Title = "Test API",
                    Description = "Test API.",
                    TermsOfService = "None",
                    Contact = new Contact { Name = "Company", Email = "info@company.com", Url = "http://company.com/" }
                });
                // Set the comments path for the Swagger JSON and UI.
                var xmlFile = $"{Assembly.GetEntryAssembly().GetName().Name}.xml";
                var xmlPath = Path.Combine(AppContext.BaseDirectory, xmlFile);
                c.IncludeXmlComments(xmlPath);
                //JWT Authorization https://ppolyzos.com/2017/10/30/add-jwt-bearer-authorization-to-swagger-and-asp-net-core/
                var security = new Dictionary<string, IEnumerable<string>> { { "Bearer", new string[] { } } };
                c.AddSecurityDefinition("Bearer", new ApiKeyScheme
                {
                    Description = "JWT Authorization header using the Bearer scheme. Example: \"Authorization: Bearer {token}\"",
                    Name = "Authorization",
                    In = "header",
                    Type = "apiKey"
                });
                c.AddSecurityRequirement(security);
            });
            //Cookie Authentication https://docs.microsoft.com/en-us/aspnet/core/security/authentication/cookie?view=aspnetcore-2.1&tabs=aspnetcore2x
            services.AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
                .AddCookie(options =>
                {
                    options.AccessDeniedPath = "/account/unauthorized";
                    options.LoginPath = "/account/login";
                    options.ExpireTimeSpan = TimeSpan.FromHours(24);
                });
            //JWT Authentication https://auth0.com/blog/securing-asp-dot-net-core-2-applications-with-jwts/
            services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
                .AddJwtBearer(options =>
                {
                    options.TokenValidationParameters = new TokenValidationParameters()
                    {
                        ValidateIssuer = true,
                        ValidateAudience = true,
                        ValidateLifetime = true,
                        ValidateIssuerSigningKey = true,
                        ValidIssuer = Configuration["JwtIssuer"],
                        ValidAudience = Configuration["JwtIssuer"],
                        IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(Configuration["JwtKey"]))
                    };
                });
            //CORS configuration https://docs.microsoft.com/en-us/aspnet/core/security/cors?view=aspnetcore-2.1
            services.AddCors(options =>
            {
                options.AddPolicy("Cors", builder =>
                {
                    builder.AllowAnyOrigin().AllowAnyHeader().AllowAnyMethod();
                });
            });
            services.Configure<MvcOptions>(options =>
            {
                options.Filters.Add(new CorsAuthorizationFilterFactory("Cors"));
            });
            //Memory Cache configuration => https://docs.microsoft.com/en-us/aspnet/core/performance/caching/memory?view=aspnetcore-2.1
            services.AddMemoryCache();
            //Response compression configuration => https://docs.microsoft.com/en-us/aspnet/core/performance/response-compression?view=aspnetcore-2.1
            services.AddResponseCompression();
            services.Configure<GzipCompressionProviderOptions>(options =>
            {
                options.Level = System.IO.Compression.CompressionLevel.Fastest;
            });
        }

        // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
        public void Configure(IApplicationBuilder app, IHostingEnvironment env)
        {
            //Errors configuration
            app.UseDeveloperExceptionPage();
            //Authentication configuration
            app.UseAuthentication();
            //Static files configuration: http://fiyazhasan.me/story-of-file-uploading-in-asp-net-core-part-iii-streaming-files/
            app.UseStaticFiles();
            //Swagger configuration
            app.UseSwagger();
            app.UseSwaggerUI(c =>
            {
                c.RoutePrefix = "api-explorer";
                // Adding the relative path for the virtual directory: https://github.com/domaindrivendev/Swashbuckle/issues/971
                c.SwaggerEndpoint("../swagger/v1/swagger.json", "V1");
            });
            //CORS configuration https://docs.microsoft.com/en-us/aspnet/core/security/cors?view=aspnetcore-2.1
            app.UseCors("Cors");
            //Response compression configuration => https://docs.microsoft.com/en-us/aspnet/core/performance/response-compression?view=aspnetcore-2.1
            app.UseResponseCompression();
            //MVC configuration
            app.UseMvc(routes =>
            {
                routes.MapRoute(
                    name: "default",
                    template: "{controller=Home}/{action=Index}/{id?}");
            });
        }
    }
}
```
### Extending the base database model
```cs
using NovusConsulting.Data.Models;
using Test.Api.Data.Entities;
using System.Collections.Generic;

namespace Test.Api.Models
{
    public class DatabaseModel : AdministrationSchemaModel
    {
        public DatabaseModel()
        {
            this.Department = new List<Department>();
            this.Employee = new List<Employee>();
            this.EmployeeCheckin = new List<EmployeeCheckin>();
        }

        public List<Department> Department { get; set; }
        public List<Employee> Employee { get; set; }
        public List<EmployeeCheckin> EmployeeCheckin { get; set; }
    }
}
```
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