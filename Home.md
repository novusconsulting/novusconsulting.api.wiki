# Introduction

The following nuget packages:

* NovusConsulting.Data
* NovusConsulting.Data.SqlServer
* NovusConsulting.Api

represent an application library for developing ASP.NET Core MVC 3.0 applications utilizing: Microsoft SQL Server, REST API, MVC, Cookie/Bearer Authentication, jQuery, and Bootstrap.

# The back-end

## Application settings file

```json
{
  "JwtKey": "applicationmanagementsystem",
  "JwtIssuer": "http://localhost:5000/",
  "ConnectionString": "Server=localhost;Database=Application_V1;Trusted_Connection=True;MultipleActiveResultSets=true;",
  "Localization": "/locales/__lng__.json",
  "UseProxy": "False",
  "ProxyUrl": "http://www.proxy.com",
  "GeneratePostLogs": "True",
  "GeneratePutLogs": "True",
  "GenerateDeleteLogs": "True",
  "GenerateGetLogs": "False",
  "FlexmonsterLicenceKey": "N/A"
}
```

## Creating new entities

```csharp
using NovusConsulting.Data;
using System.Collections.Generic;

namespace Application.Api.Data.Entities
{
    public class Department : BaseEntity
    {
        public Department()
        {
            this.EmployeeCollection = new List<Employee>();
        }
        public string Code { get; set; }
        public string Name { get; set; }
        public string Description { get; set; }
        public ICollection<Employee> EmployeeCollection { get; set; }
    }
}
```
```csharp
using Newtonsoft.Json;
using NovusConsulting.Data;

namespace Application.Api.Data.Entities
{
    public class Employee : BaseEntity
    {
        public Employee() { }
        public string Name { get; set; }
        public string Surname { get; set; }
        public int DepartmentId { get; set; }
        public string DepartmentText
        {
            get
            {
                if (this.DepartmentObject != null) { return this.DepartmentObject.Description; }
                else { return null; }
            }
            set { }
        }
        [JsonIgnore]
        public Department DepartmentObject { get; set; }
        public string Email { get; set; }
        public string MobilePhone { get; set; }
        public string WorkPhone { get; set; }
        public string Address { get; set; }
        public string ImageUrl { get; set; }
    }
}
```

## Creating new entity configurations

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;
using Application.Api.Data.Entities;

namespace Application.Api.Data.SqlServer.Configurations
{
    public class DepartmentConfiguration : IEntityTypeConfiguration<Department>
    {
        public void Configure(EntityTypeBuilder<Department> builder)
        {
            builder.HasKey(x => x.Id);
            builder.Property(x => x.Id).ValueGeneratedOnAdd();
            builder.HasMany(x => x.EmployeeCollection)
                .WithOne(x => x.DepartmentObject)
                .HasForeignKey(x => x.DepartmentId)
                .OnDelete(DeleteBehavior.Restrict);
            builder.ToTable("Department");
        }
    }
}
```

```csharp
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;
using Application.Api.Data.Entities;

namespace Application.Api.Data.SqlServer.Configurations
{
    public class EmployeeConfiguration : IEntityTypeConfiguration<Employee>
    {
        public void Configure(EntityTypeBuilder<Employee> builder)
        {
            builder.HasKey(x => x.Id);
            builder.Property(x => x.Id).ValueGeneratedOnAdd();
            builder.HasOne(x => x.DepartmentObject)
                .WithMany(x => x.EmployeeCollection)
                .HasForeignKey(x => x.DepartmentId)
                .OnDelete(DeleteBehavior.Restrict);
            builder.Ignore(x => x.DepartmentText);
            builder.ToTable("Employee");
        }
    }
}
```

## Extending and implementing the application database context

```csharp
using Microsoft.EntityFrameworkCore;
using Application.Api.Data.Entities;
using Application.Api.Data.SqlServer.Configurations;

namespace Application.Api.Data.SqlServer
{
    public class ApplicationDbContext : NovusConsulting.Data.SqlServer.ApplicationDbContext
    {
        public ApplicationDbContext() { }
        public ApplicationDbContext(string connectionString) : base(connectionString) { }
        public DbSet<Department> Department { get; set; }
        public DbSet<Employee> Employee { get; set; }
        protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
        {
            base.OnConfiguring(optionsBuilder);
        }
        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            modelBuilder.ApplyConfiguration(new DepartmentConfiguration());
            modelBuilder.ApplyConfiguration(new EmployeeConfiguration());
            base.OnModelCreating(modelBuilder);
        }
    }
}
```

## Extending and implementing the data layer

```csharp
using System.Collections.Generic;
using System.Data;
using System.Dynamic;
using NovusConsulting.Data;
using NovusConsulting.Data.Entities;
using NovusConsulting.Data.Models;

namespace Application.Api.Data.SqlServer
{
    public class DataLayer : NovusConsulting.Data.SqlServer.DataLayer
    {
        public DataLayer(ConfigurationModel configuration) : base(configuration)
        {
            _configuration = configuration;
            _dbContext = new ApplicationDbContext(_configuration.ConnectionString);
        }

        public override void SaveChanges()
        {
            base.SaveChanges();
        }

        public override void Seed()
        {
            base.Seed();
        }

        public override IRepository<E> GetRepository<E>()
        {
            return base.GetRepository<E>();
        }

        public override List<ExpandoObject> Extract(string filePath, EtlProcess etlProcess)
        {
            return base.Extract(filePath, etlProcess);
        }

        public override List<ExpandoObject> Transform(EtlProcess etlProcess, List<ExpandoObject> data)
        {
            return base.Transform(etlProcess, data);
        }

        public override DataTable Map(EtlProcess etlProcess, List<ExpandoObject> data, int etlProcessTransactionId = 0)
        {
            return base.Map(etlProcess, data, etlProcessTransactionId);
        }

        public override void Load(EtlProcess etlProcess, DataTable dataTable)
        {
            base.Load(etlProcess, dataTable);
        }

        public override void Rollback(int etlProcessTransactionId)
        {
            base.Rollback(etlProcessTransactionId);
        }

        public override void Deploy(string filePath, int schemaId)
        {
            base.Deploy(filePath, schemaId);
        }

        public override void Process(string filePath, int schemaId)
        {
            base.Process(filePath, schemaId);
        }

        public override void Clean(string filePath, int schemaId)
        {
            base.Clean(filePath, schemaId);
        }

        public override void Backup(string filePath, int schemaId)
        {
            base.Backup(filePath, schemaId);
        }

        public override void Restore(string filePath, int schemaId)
        {
            base.Restore(filePath, schemaId);
        }

        public override void Delete(string filePath, int schemaId)
        {
            base.Delete(filePath, schemaId);
        }

        public override PagedResultExpandoModel Get(int schemaId, GetModel model)
        {
            return base.Get(schemaId, model);
        }

        public override void FormatExcel(string exportDirectory, string path, FormatExcelModel model)
        {
            base.FormatExcel(exportDirectory, path, model);
        }

        public override void Dispose(bool disposing)
        {
            base.Dispose(disposing);
        }
    }
}
```

## Extending and implementing the base controller

```csharp
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Hosting;
using NovusConsulting.Data;
using NovusConsulting.Data.Entities;
using NovusConsulting.Data.Helpers;
using NovusConsulting.Data.Models;
using NovusConsulting.Data.ViewModels;
using System;
using System.Collections.Generic;

namespace Application.Api.Controllers
{
    public class BaseController : NovusConsulting.Api.BaseController
    {
        public BaseController(
            IWebHostEnvironment webHostEnvironment,
            IHostApplicationLifetime hostApplicationLifetime,
            IConfiguration configuration,
            IDataLayer dataLayer)
            : base(
                  webHostEnvironment,
                  hostApplicationLifetime,
                  configuration,
                  dataLayer)
        { }

        protected override ApplicationViewModel GetApplicationViewModel()
        {
            return base.GetApplicationViewModel();
        }

        protected override ConfigurationModel GetConfiguration()
        {
            return base.GetConfiguration();
        }

        protected override string GetFilePath()
        {
            return base.GetFilePath();
        }

        protected override LoginResponseModel Login(LoginModel model)
        {
            return base.Login(model);
        }

        protected override void Logout()
        {
            base.Logout();
        }

        protected override LoginResponseModel Token(LoginModel model)
        {
            return base.Token(model);
        }

        protected override IActionResult Post<E>([FromBody] E entity, DateTime? createdDateTime = null, DateTime? updatedDateTime = null)
        {
            return base.Post(entity, createdDateTime, updatedDateTime);
        }

        protected override IActionResult Put<E>([FromRoute] int id, [FromBody] E entity, DateTime? createdDateTime = null, DateTime? updatedDateTime = null)
        {
            return base.Put(id, entity, createdDateTime, updatedDateTime);
        }

        protected override IActionResult Delete<E>([FromRoute] int id)
        {
            return base.Delete<E>(id);
        }

        protected override IActionResult Get<E>([FromQuery] GetModel model)
        {
            return base.Get<E>(model);
        }

        protected override IActionResult Get<E>([FromRoute] int id, [FromQuery] List<string> fields)
        {
            return base.Get<E>(id, fields);
        }

        protected override bool UserHasModulePrivilege(string module, string operation)
        {
            return base.UserHasModulePrivilege(module, operation);
        }

        protected override bool UserHasSchemaPrivilege(string schema)
        {
            return base.UserHasSchemaPrivilege(schema);
        }

        protected override bool UserHasReportPrivilege(string report)
        {
            return base.UserHasReportPrivilege(report);
        }

        protected override bool UserHasRole(string role)
        {
            return base.UserHasRole(role);
        }

        protected override bool UserIsAdministrator()
        {
            return base.UserIsAdministrator();
        }

        protected override int GetUserId()
        {
            return base.GetUserId();
        }

        protected override UserAgent GetUserAgent()
        {
            return base.GetUserAgent();
        }

        protected override void Load(EtlProcess entity)
        {
            base.Load(entity);
        }
    }
}
```

## Implementing the entity REST controllers

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Hosting;
using NovusConsulting.Data;
using NovusConsulting.Data.Models;
using Application.Api.Data.Entities;

namespace Application.Api.Controllers.Rest
{
    [Authorize(AuthenticationSchemes = CookieAuthenticationDefaults.AuthenticationScheme + "," + JwtBearerDefaults.AuthenticationScheme)]
    [Produces("application/json")]
    [Route("api/v1/[controller]")]
    [ApiExplorerSettings(GroupName = "v1")]
    [Area("v1")]
    public class DepartmentController : Application.Api.Controllers.BaseController
    {
        public DepartmentController(
            IWebHostEnvironment webHostEnvironment,
            IHostApplicationLifetime hostApplicationLifetime,
            IConfiguration configuration,
            IDataLayer dataLayer)
            : base(
                  webHostEnvironment,
                  hostApplicationLifetime,
                  configuration,
                  dataLayer)
        { }

        /// <summary>
        /// POST
        /// </summary>
        /// <param name="entity"></param>
        /// <response code="200">Returns the entity</response>        
        /// <response code="400">If the request is not valid</response>
        /// <response code="401">If the user is not authenticated or authorized</response>
        /// <response code="500">If there is an internal server error</response>        
        [HttpPost]
        [ProducesResponseType(typeof(Department), 200)]
        [ProducesResponseType(typeof(BadRequestResponseModel), 400)]
        [ProducesResponseType(typeof(void), 401)]
        [ProducesResponseType(typeof(InternalServerErrorResponseModel), 500)]
        public IActionResult Post([FromBody] Department entity) { return base.Post(entity); }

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
        [ProducesResponseType(typeof(Department), 200)]
        [ProducesResponseType(typeof(BadRequestResponseModel), 400)]
        [ProducesResponseType(typeof(void), 401)]
        [ProducesResponseType(typeof(InternalServerErrorResponseModel), 500)]
        public IActionResult Put([FromRoute] int id, [FromBody] Department entity) { return base.Put(id, entity); }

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
        public IActionResult Delete([FromRoute] int id) { return base.Delete<Department>(id); }

        /// <summary>
        /// GET
        /// </summary>
        /// <param name="model"></param>
        /// <response code="200">Returns the paged list of entities</response>        
        /// <response code="400">If the request is not valid</response>
        /// <response code="401">If the user is not authenticated or authorized</response>
        /// <response code="500">If there is an internal server error</response>        
        [HttpGet]
        [ProducesResponseType(typeof(PagedResultModel<Department>), 200)]
        [ProducesResponseType(typeof(BadRequestResponseModel), 400)]
        [ProducesResponseType(typeof(void), 401)]
        [ProducesResponseType(typeof(InternalServerErrorResponseModel), 500)]
        public IActionResult Get([FromQuery] GetModel model) { return base.Get<Department>(model); }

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
        [ProducesResponseType(typeof(Department), 200)]
        [ProducesResponseType(typeof(BadRequestResponseModel), 400)]
        [ProducesResponseType(typeof(void), 401)]
        [ProducesResponseType(typeof(InternalServerErrorResponseModel), 500)]
        public IActionResult Get([FromRoute] int id, [FromQuery] List<string> fields) { return base.Get<Department>(id, fields); }
    }
}
```

```csharp
using System.Collections.Generic;
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Hosting;
using NovusConsulting.Data;
using NovusConsulting.Data.Models;
using Application.Api.Data.Entities;

namespace Application.Api.Controllers.Rest
{
    [Authorize(AuthenticationSchemes = CookieAuthenticationDefaults.AuthenticationScheme + "," + JwtBearerDefaults.AuthenticationScheme)]
    [Produces("application/json")]
    [Route("api/v1/[controller]")]
    [ApiExplorerSettings(GroupName = "v1")]
    [Area("v1")]
    public class EmployeeController : Application.Api.Controllers.BaseController
    {
        public EmployeeController(
            IWebHostEnvironment webHostEnvironment,
            IHostApplicationLifetime hostApplicationLifetime,
            IConfiguration configuration,
            IDataLayer dataLayer)
            : base(
                  webHostEnvironment,
                  hostApplicationLifetime,
                  configuration,
                  dataLayer)
        { }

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
        public IActionResult Post([FromBody] Employee entity) { return base.Post(entity); }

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
        public IActionResult Put([FromRoute] int id, [FromBody] Employee entity) { return base.Put(id, entity); }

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
        public IActionResult Delete([FromRoute] int id) { return base.Delete<Employee>(id); }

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
        public IActionResult Get([FromQuery] GetModel model) { return base.Get<Employee>(model); }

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
        public IActionResult Get([FromRoute] int id, [FromQuery] List<string> fields) { return base.Get<Employee>(id, fields); }
    }
}
```

## Implementing the entity MVC controllers

```csharp
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.Hosting;
using NovusConsulting.Data;

namespace Application.Api.Controllers
{
    [Authorize(AuthenticationSchemes = CookieAuthenticationDefaults.AuthenticationScheme)]
    public class HumanResourcesController : Application.Api.Controllers.BaseController
    {
        public HumanResourcesController(
            IWebHostEnvironment webHostEnvironment,
            IHostApplicationLifetime hostApplicationLifetime,
            IConfiguration configuration,
            IDataLayer dataLayer)
            : base(
                  webHostEnvironment,
                  hostApplicationLifetime,
                  configuration,
                  dataLayer)
        { }

        public IActionResult Department() { return View(); }
        public IActionResult Employee() { return View(); }
    }
}
```

## Implementing the account MVC controller

```csharp
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Configuration;
using NovusConsulting.Data;
using NovusConsulting.Data.ViewModels;
using NovusConsulting.Data.Models;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Hosting;

namespace Application.Api.Controllers
{
    public class AccountController : Application.Api.Controllers.BaseController
    {
        public AccountController(
            IWebHostEnvironment webHostEnvironment,
            IHostApplicationLifetime hostApplicationLifetime,
            IConfiguration configuration,
            IDataLayer dataLayer)
            : base(
                  webHostEnvironment,
                  hostApplicationLifetime,
                  configuration,
                  dataLayer)
        { }

        public IActionResult Login()
        {
            var viewModel = new LoginViewModel();
            viewModel.Message = "";
            viewModel.Localization = base.GetConfiguration().Localization;
            return View(viewModel);
        }

        [HttpPost]
        public IActionResult Login(LoginModel model)
        {
            var response = base.Login(model);
            if (response.Success) { return RedirectToAction("Index", "Home"); }
            else
            {
                var viewModel = new LoginViewModel();
                viewModel.Message = "Invalid login attempt.";
                viewModel.Localization = base.GetConfiguration().Localization;
                return View(viewModel);
            }
        }

        [Authorize(AuthenticationSchemes = CookieAuthenticationDefaults.AuthenticationScheme)]
        public IActionResult Logout()
        {
            base.Logout();
            return RedirectToAction("Index", "Home");
        }
    }
}
```

## Startup configuration

```csharp
using System;
using System.IO;
using System.Reflection;
using System.Text;
using Microsoft.AspNetCore.Authentication.Cookies;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http.Features;
using Microsoft.AspNetCore.ResponseCompression;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.IdentityModel.Tokens;
using Microsoft.OpenApi.Models;

namespace Application.Api
{
    public class Startup
    {
        public Startup(IConfiguration configuration, IWebHostEnvironment webHostEnvironment)
        {
            Configuration = configuration;
            WebHostEnvironment = webHostEnvironment;
        }

        public IConfiguration Configuration { get; }
        public IWebHostEnvironment WebHostEnvironment { get; set; }

        // This method gets called by the runtime. Use this method to add services to the container.
        public void ConfigureServices(IServiceCollection services)
        {
            //Configuration model
            var configuration = new NovusConsulting.Data.Models.ConfigurationModel()
            {
                JwtKey = Configuration["JwtKey"],
                JwtIssuer = Configuration["JwtIssuer"],
                ConnectionString = Configuration["ConnectionString"],
                Localization = Configuration["Localization"],
                UseProxy = Convert.ToBoolean(Configuration["UseProxy"]),
                ProxyUrl = Configuration["ProxyUrl"],
                GeneratePostLogs = Convert.ToBoolean(Configuration["GeneratePostLogs"]),
                GeneratePutLogs = Convert.ToBoolean(Configuration["GeneratePutLogs"]),
                GenerateDeleteLogs = Convert.ToBoolean(Configuration["GenerateDeleteLogs"]),
                GenerateGetLogs = Convert.ToBoolean(Configuration["GenerateGetLogs"]),
                FlexmonsterLicenceKey = Configuration["FlexmonsterLicenceKey"]
            };
            //Data layer configuration
            services.AddScoped<NovusConsulting.Data.IDataLayer>(implementation => new Application.Api.Data.SqlServer.DataLayer(configuration));
            //MVC and json camelcase configuration
            services.AddMvc().AddNewtonsoftJson(options =>
            {
                options.SerializerSettings.ContractResolver = new Newtonsoft.Json.Serialization.DefaultContractResolver();
                options.SerializerSettings.DateFormatString = "dd/MM/yyyy HH:mm:ss";
                options.SerializerSettings.ReferenceLoopHandling = Newtonsoft.Json.ReferenceLoopHandling.Ignore;
                options.SerializerSettings.Converters.Add(new Newtonsoft.Json.Converters.StringEnumConverter()); //https://gist.github.com/regisdiogo/27f62ef83a804668eb0d9d0f63989e3e
            });
            //https://stackoverflow.com/questions/40364226/multipart-body-length-limit-exceeded-exception
            services.Configure<FormOptions>(x =>
            {
                x.MultipartBodyLengthLimit = long.MaxValue;
            });
            //Swagger configuration
            services.AddSwaggerGen(c =>
            {
                c.SwaggerDoc("v1", new OpenApiInfo
                {
                    Version = "v1",
                    Title = "Application API",
                    Description = "Application API is an awesome API.",
                    TermsOfService = new Uri("http://www.company.com"),
                    Contact = new OpenApiContact { Name = "Company", Email = "info@company.com", Url = new Uri("http://www.company.com") }
                });
                // Set the comments path for the Swagger JSON and UI.
                var xmlFile = $"{Assembly.GetEntryAssembly().GetName().Name}.xml";
                var xmlPath = Path.Combine(AppContext.BaseDirectory, xmlFile);
                c.IncludeXmlComments(xmlPath);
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
            //Response compression configuration => https://docs.microsoft.com/en-us/aspnet/core/performance/response-compression?view=aspnetcore-2.1
            services.AddResponseCompression();
            services.Configure<GzipCompressionProviderOptions>(options =>
            {
                options.Level = System.IO.Compression.CompressionLevel.Fastest;
            });
            //Default ASP.NET Core
            services.AddControllersWithViews();
        }

        // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
        public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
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
            //Response compression configuration => https://docs.microsoft.com/en-us/aspnet/core/performance/response-compression?view=aspnetcore-2.1
            app.UseResponseCompression();
            //Default ASP.NET Core
            app.UseRouting();
            app.UseAuthorization();
            app.UseEndpoints(endpoints =>
            {
                endpoints.MapControllerRoute(
                    name: "default",
                    pattern: "{controller=Home}/{action=Index}/{id?}");
            });
        }
    }
}
```

## Program configuration

```csharp
using System;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using NovusConsulting.Data;

namespace Application.Api
{
    public class Program
    {
        public static void Main(string[] args)
        {
            //Seed => https://stackoverflow.com/questions/45885019/asp-net-core-2-get-instance-of-db-context?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa
            var host = CreateHostBuilder(args).Build();
            var serviceScopeFactory = (IServiceScopeFactory)host.Services.GetService(typeof(IServiceScopeFactory));
            using (var scope = serviceScopeFactory.CreateScope())
            {
                try
                {
                    var services = scope.ServiceProvider;
                    var dataLayer = services.GetRequiredService<IDataLayer>();
                    var configuration = services.GetRequiredService<IConfiguration>();
                    var webHostEnvironment = services.GetRequiredService<IWebHostEnvironment>();
                    dataLayer.Seed();
                }
                catch (Exception exception)
                {
                    var message = string.Format("{0}: {1}", exception.Message, exception.StackTrace);
                    Console.WriteLine(message);
                }
            }
            host.Run();
        }

        public static IHostBuilder CreateHostBuilder(string[] args) =>
            Host.CreateDefaultBuilder(args)
                .ConfigureWebHostDefaults(webBuilder =>
                {
                    webBuilder.UseStartup<Startup>();
                });
    }
}
```

## The complete list of nuget references

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>netcoreapp3.0</TargetFramework>
  </PropertyGroup>

  <PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Debug|AnyCPU'">
    <DocumentationFile>C:\Projects\Application\Application.Api\Application.Api.xml</DocumentationFile>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.AspNetCore.Mvc.NewtonsoftJson" Version="3.0.0" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.Tools" Version="3.0.0">
      <PrivateAssets>all</PrivateAssets>
      <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
    </PackageReference>
    <PackageReference Include="Microsoft.Extensions.Logging.Debug" Version="3.0.0" />
    <PackageReference Include="Microsoft.VisualStudio.Web.CodeGeneration.Design" Version="3.0.0" />
    <PackageReference Include="NovusConsulting.Api" Version="3.0.4" />
    <PackageReference Include="NovusConsulting.Data" Version="3.0.4" />
    <PackageReference Include="NovusConsulting.Data.SqlServer" Version="3.0.4" />
    <PackageReference Include="Swashbuckle.AspNetCore" Version="5.0.0-rc4" />
  </ItemGroup>

</Project>
```

# The front-end

## Implementing the login view

```cshtml
@model NovusConsulting.Data.ViewModels.LoginViewModel
@{
    Layout = null;
}
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Login</title>
    <link rel="stylesheet" href="~/lib/bootstrap/dist/css/bootstrap.min.css" />
    <link rel="stylesheet" href="~/css/site.css" />
</head>
<body>
    <div class="row" style="margin: 300px;">
        <div class="col-lg-12">
            <h3 class="font-bold">Welcome to the application administration panel</h3>
            <hr />
            <form class="m-t" role="form" method="post" action="@Url.Action("Login", "Account")">
                <div class="form-group">
                    <label>Username</label>
                    <input type="text" name="Username" class="form-control" required>
                </div>
                <div class="form-group">
                    <label>Password</label>
                    <input type="password" name="Password" class="form-control" required>
                </div>
                <button type="submit" class="btn btn-primary">Login</button>
            </form>
            <span style="color: red;">@Model.Message</span>
            <hr />
            <div class="row">
                <div class="col-lg-6">
                    Company
                </div>
                <div class="col-lg-6 text-right">
                    <small>© @DateTime.Now.Year</small>
                </div>
            </div>
        </div>
    </div>
    <script src="~/lib/jquery/jquery.min.js"></script>
    <script src="~/lib/bootstrap/dist/js/bootstrap.bundle.min.js"></script>
    <script src="~/js/site.js" asp-append-version="true"></script>
    <script type="text/javascript">
        $(document).ready(function () { });
    </script>
</body>
</html>
```

## Implementing the layout view

```cshtml
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>@ViewData["Title"] - Application.Api</title>
    <link rel="stylesheet" href="~/lib/bootstrap/dist/css/bootstrap.min.css" />
    <link rel="stylesheet" href="~/css/site.css" />
    <link rel="stylesheet" href="~/lib/datatables/css/dataTables.bootstrap4.min.css" />
</head>
<body>
    <header>
        <nav class="navbar navbar-expand-sm navbar-toggleable-sm navbar-light bg-white border-bottom box-shadow mb-3">
            <div class="container">
                <a class="navbar-brand" asp-area="" asp-controller="Home" asp-action="Index">Application.Api</a>
                <button class="navbar-toggler" type="button" data-toggle="collapse" data-target=".navbar-collapse" aria-controls="navbarSupportedContent"
                        aria-expanded="false" aria-label="Toggle navigation">
                    <span class="navbar-toggler-icon"></span>
                </button>
                <div class="navbar-collapse collapse d-sm-inline-flex flex-sm-row-reverse">
                    <ul class="navbar-nav flex-grow-1">
                        <li class="nav-item">
                            <a class="nav-link text-dark" asp-area="" asp-controller="Home" asp-action="Index">Home</a>
                        </li>
                        <li class="nav-item">
                            <a class="nav-link text-dark" asp-area="" asp-controller="HumanResources" asp-action="Department">Departments</a>
                        </li>
                        <li class="nav-item">
                            <a class="nav-link text-dark" asp-area="" asp-controller="HumanResources" asp-action="Employee">Employees</a>
                        </li>
                        <li class="nav-item">
                            <a class="nav-link text-dark" asp-area="" asp-controller="Account" asp-action="Logout">Logout</a>
                        </li>
                    </ul>
                </div>
            </div>
        </nav>
    </header>
    <div class="container">
        <main role="main" class="pb-3">
            @RenderBody()
        </main>
    </div>

    <footer class="border-top footer text-muted">
        <div class="container">
            &copy; 2019 - Application.Api
        </div>
    </footer>
    <script src="~/lib/jquery/jquery.min.js"></script>
    <script src="~/lib/bootstrap/dist/js/bootstrap.bundle.min.js"></script>
    <script src="~/js/site.js" asp-append-version="true"></script>
    <script src="~/lib/datatables/js/jquery.dataTables.min.js"></script>
    <script src="~/lib/datatables/js/dataTables.bootstrap4.min.js"></script>
    <script src="~/lib/sweetalert/sweetalert.min.js"></script>
    @RenderSection("Scripts", required: false)
</body>
</html>
```

## Implementing the entity views

```cshtml
@{
    ViewData["Title"] = "Departments";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

<div class="row">
    <div class="col-lg-12">
        <button type="button" class="btn btn-primary" onclick="newDepartment();">New department</button>
    </div>
</div>
<div class="row">
    <div class="col-lg-12">
        <div class="ibox">
            <div class="ibox-content">
                <div class="modal inmodal" id="departmentmodal" tabindex="-1" role="dialog" aria-hidden="true">
                    <div class="modal-dialog">
                        <div class="modal-content animated bounceInRight">
                            <div class="modal-header">
                                <h4 class="modal-title">Department</h4>
                            </div>
                            <div class="modal-body">
                                <div class="form-group">
                                    <label>#</label>
                                    <input id="txtId" type="number" class="form-control" disabled />
                                </div>
                                <div class="form-group">
                                    <label>Code</label>
                                    <input id="txtCode" type="text" class="form-control" />
                                </div>
                                <div class="form-group">
                                    <label>Name</label>
                                    <input id="txtName" type="text" class="form-control" />
                                </div>
                                <div class="form-group">
                                    <label>Description</label>
                                    <input id="txtDescription" type="text" class="form-control" />
                                </div>
                            </div>
                            <div class="modal-footer">
                                <button type="button" class="btn btn-primary" data-dismiss="modal">Close</button>
                                <button type="button" class="btn btn-primary" onclick="saveDepartment();">Save</button>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="row">
                    <div class="col-lg-12">
                        <div class="table-responsive">
                            <table id="departmenttable" class="table table-bordered">
                                <thead>
                                    <tr>
                                        <th></th>
                                        <th></th>
                                        <th>#</th>
                                        <th>Code</th>
                                        <th>Name</th>
                                        <th>Description</th>
                                        <th>Created</th>
                                        <th>Updated</th>
                                    </tr>
                                </thead>
                                <tbody></tbody>
                            </table>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</div>

@section scripts {
    <script type="text/javascript">
        var DEPARTMENT_URL = '@Url.Action("Get", "Department", new { Area = "v1" })';
        $(document).ready(function () {
            searchDepartment();
        });
        function newDepartment() {
            $("#txtId").val("");
            $("#txtCode").val("");
            $("#txtName").val("");
            $("#txtDescription").val("");
            $("#departmentmodal").modal();
        }
        function saveDepartment() {
            if ($("#txtCode").val().trim().length == 0) {
                swal("Information", "Code is required.", "info");
                $("#txtCode").focus();
                return;
            }
            if ($("#txtName").val().trim().length == 0) {
                swal("Information", "Name is required.", "info");
                $("#txtName").focus();
                return;
            }
            if ($("#txtDescription").val().trim().length == 0) {
                swal("Information", "Description is required.", "info");
                $("#txtDescription").focus();
                return;
            }
            var id = 0;
            if ($("#txtId").val().trim().length > 0) {
                id = parseInt($("#txtId").val());
            }
            var department =
            {
                Id: id,
                Code: $("#txtCode").val(),
                Name: $("#txtName").val(),
                Description: $("#txtDescription").val()
            };
            $.ajax({
                url: department.Id > 0 ? DEPARTMENT_URL + '/' + department.Id : DEPARTMENT_URL,
                type: department.Id > 0 ? 'PUT' : 'POST',
                dataType: 'json',
                contentType: 'application/json',
                data: JSON.stringify(department),
                success: function (data, textStatus, jQxhr) {
                    $("#txtId").val(data.Id);
                    var table = $("#departmenttable").DataTable();
                    if (id > 0) {
                        table.row('#departmentrow-' + id).data(data).draw();
                    }
                    else {
                        table.row.add(data).draw(false);
                    }
                    swal("Success", "Entity saved successfully.", "success");
                },
                error: function (jqXhr, textStatus, errorThrown) {
                    swal("Error", errorThrown, "error");
                }
            });
        }
        function searchDepartment() {
            var url = DEPARTMENT_URL + '?AllRows=True&Fields=Id&Fields=Code&Fields=Name&Fields=Description&' +
                'Fields=CreatedDateTime&Fields=UpdatedDateTime';
            $.ajax({
                url: url,
                dataType: 'json',
                type: 'GET',
                contentType: 'application/json',
                success: function (data, textStatus, jQxhr) {
                    $("#departmenttable").DataTable({
                        destroy: true,
                        pageLength: 100,
                        data: data.List,
                        columns: [
                            {
                                mRender: function (data, type, row) {
                                    return '<button type="button" class="btn btn-primary" onclick="editDepartment(' + row.Id + ');">Edit</button>';
                                }
                            },
                            {
                                mRender: function (data, type, row) {
                                    return '<button type="button" class="btn btn-primary" onclick="deleteDepartment(' + row.Id + ');">Delete</button>';
                                }
                            },
                            { data: 'Id' },
                            { data: 'Code' },
                            { data: 'Name' },
                            { data: 'Description' },
                            { data: 'CreatedDateTime' },
                            { data: 'UpdatedDateTime' }
                        ],
                        "createdRow": function (row, data, index) {
                            row.setAttribute("id", "departmentrow-" + data.Id);
                        }
                    });
                },
                error: function (jqXhr, textStatus, errorThrown) {
                    swal("Error", errorThrown, "error");
                }
            });
        }
        function editDepartment(id) {
            $.get(DEPARTMENT_URL + '/' + id, function (data) {
                $("#txtId").val(data.Id);
                $("#txtCode").val(data.Code);
                $("#txtName").val(data.Name);
                $("#txtDescription").val(data.Description);
                $("#departmentmodal").modal();
            }).fail(function (jqXHR, textStatus, errorThrown) { swal("Error", errorThrown, "error"); });
        }
        function deleteDepartment(id) {
            swal({
                title: "Are you sure?",
                text: "You will not be able to recover this entity.",
                icon: "warning",
                buttons: true,
                dangerMode: true,
            }).then((ok) => {
                if (ok) {
                    $.ajax({
                        url: DEPARTMENT_URL + '/' + id,
                        type: 'DELETE',
                        success: function (jqXhr, textStatus, errorThrown) {
                            var table = $('#departmenttable').DataTable();
                            table.row('#departmentrow-' + id).remove().draw();
                            swal("Success", "Entity deleted successfully.", "success");
                        },
                        error: function (jqXhr, textStatus, errorThrown) {
                            swal("Error", errorThrown, "error");
                        }
                    });
                }
            });
        }
    </script>
}
```

```cshtml
@{
    ViewData["Title"] = "Employees";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

<div class="row">
    <div class="col-lg-12">
        <button type="button" class="btn btn-primary" onclick="newEmployee();">New employee</button>
    </div>
</div>
<div class="row">
    <div class="col-lg-12">
        <div class="ibox">
            <div class="ibox-content">
                <div class="modal inmodal" id="employeemodal" tabindex="-1" role="dialog" aria-hidden="true">
                    <div class="modal-dialog">
                        <div class="modal-content animated bounceInRight">
                            <div class="modal-header">
                                <h4 class="modal-title">Employee</h4>
                            </div>
                            <div class="modal-body">
                                <div class="form-group">
                                    <label>#</label>
                                    <input id="txtId" type="number" class="form-control" disabled />
                                </div>
                                <div class="form-group">
                                    <label>Name</label>
                                    <input id="txtName" type="text" class="form-control" />
                                </div>
                                <div class="form-group">
                                    <label>Surname</label>
                                    <input id="txtSurname" type="text" class="form-control" />
                                </div>
                                <div class="form-group">
                                    <label>Department</label>
                                    <select id="ddlDepartmentId" class="form-control"></select>
                                </div>
                                <div class="form-group">
                                    <label>Email</label>
                                    <input id="txtEmail" type="email" class="form-control" />
                                </div>
                                <div class="form-group">
                                    <label>Mobile Phone</label>
                                    <input id="txtMobilePhone" type="text" class="form-control" />
                                </div>
                                <div class="form-group">
                                    <label>Work Phone</label>
                                    <input id="txtWorkPhone" type="text" class="form-control" />
                                </div>
                                <div class="form-group">
                                    <label>Address</label>
                                    <input id="txtAddress" type="text" class="form-control" />
                                </div>
                                <div class="form-group">
                                    <label>Image Url</label>
                                    <input id="txtImageUrl" type="text" class="form-control" />
                                </div>
                            </div>
                            <div class="modal-footer">
                                <button type="button" class="btn btn-primary" data-dismiss="modal">Close</button>
                                <button type="button" class="btn btn-primary" onclick="saveEmployee();">Save</button>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="row">
                    <div class="col-lg-12">
                        <div class="table-responsive">
                            <table id="employeetable" class="table table-bordered">
                                <thead>
                                    <tr>
                                        <th></th>
                                        <th></th>
                                        <th>#</th>
                                        <th>Name</th>
                                        <th>Surname</th>
                                        <th>Department</th>
                                        <th>Email</th>
                                        <th>Mobile Phone</th>
                                        <th>Work Phone</th>
                                        <th>Address</th>
                                        <th>Created</th>
                                        <th>Updated</th>
                                    </tr>
                                </thead>
                                <tbody></tbody>
                            </table>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</div>

@section scripts {
    <script type="text/javascript">
        var DEPARTMENT_URL = '@Url.Action("Get", "Department", new { Area = "v1" })';
        var EMPLOYEE_URL = '@Url.Action("Get", "Employee", new { Area = "v1" })';
        $(document).ready(function () {
            $("#ddlDepartmentId").empty();
            var url = DEPARTMENT_URL + '?AllRows=True&Fields=Id&Fields=Description';
            $.get(url, function (data) {
                var option = '<option value="-1"></option>';
                $("#ddlDepartmentId").append(option);
                $.each(data.List, function (index, value) {
                    var option = '<option value="' + value.Id + '">' + value.Description + '</option>';
                    $("#ddlDepartmentId").append(option);
                });
            }).fail(function (jqXHR, textStatus, errorThrown) { swal("Error", errorThrown, "error"); });
            searchEmployee();
        });
        function newEmployee() {
            $("#txtId").val("");
            $("#txtName").val("");
            $("#txtSurname").val("");
            $("#ddlDepartmentId").val("-1");
            $("#txtEmail").val("");
            $("#txtMobilePhone").val("");
            $("#txtWorkPhone").val("");
            $("#txtAddress").val("");
            $("#txtImageUrl").val("");
            $("#employeemodal").modal();
        }
        function saveEmployee() {
            if ($("#txtName").val().trim().length == 0) {
                swal("Information", "Name is required.", "info");
                $("#txtName").focus();
                return;
            }
            if ($("#txtSurname").val().trim().length == 0) {
                swal("Information", "Surname is required.", "info");
                $("#txtSurname").focus();
                return;
            }
            if ($("#ddlDepartmentId").val() == -1) {
                swal("Information", "Department is required.", "info");
                $("#ddlDepartmentId").focus();
                return;
            }
            var id = 0;
            if ($("#txtId").val().trim().length > 0) {
                id = parseInt($("#txtId").val());
            }
            var employee =
            {
                Id: id,
                Name: $("#txtName").val(),
                Surname: $("#txtSurname").val(),
                DepartmentId: parseInt($("#ddlDepartmentId").val()),
                Email: $("#txtEmail").val(),
                MobilePhone: $("#txtMobilePhone").val(),
                WorkPhone: $("#txtWorkPhone").val(),
                Address: $("#txtAddress").val(),
                ImageUrl: $("#txtImageUrl").val()
            };
            $.ajax({
                url: employee.Id > 0 ? EMPLOYEE_URL + '/' + employee.Id : EMPLOYEE_URL,
                type: employee.Id > 0 ? 'PUT' : 'POST',
                dataType: 'json',
                contentType: 'application/json',
                data: JSON.stringify(employee),
                success: function (data, textStatus, jQxhr) {
                    $("#txtId").val(data.Id);
                    var table = $("#employeetable").DataTable();
                    if (id > 0) {
                        table.row('#employeerow-' + id).data(data).draw();
                    }
                    else {
                        table.row.add(data).draw(false);
                    }
                    swal("Success", "Entity saved successfully.", "success");
                },
                error: function (jqXhr, textStatus, errorThrown) {
                    swal("Error", errorThrown, "error");
                }
            });
        }
        function searchEmployee() {
            var url = EMPLOYEE_URL + '?AllRows=True&Fields=Id&Fields=Name&Fields=Surname&' +
                'Fields=DepartmentText&Fields=Email&Fields=MobilePhone&Fields=WorkPhone&Fields=Address&' +
                'Fields=CreatedDateTime&Fields=UpdatedDateTime';
            $.ajax({
                url: url,
                dataType: 'json',
                type: 'GET',
                contentType: 'application/json',
                success: function (data, textStatus, jQxhr) {
                    $("#employeetable").DataTable({
                        destroy: true,
                        pageLength: 100,
                        data: data.List,
                        columns: [
                            {
                                mRender: function (data, type, row) {
                                    return '<button type="button" class="btn btn-primary" onclick="editEmployee(' + row.Id + ');">Edit</button>';
                                }
                            },
                            {
                                mRender: function (data, type, row) {
                                    return '<button type="button" class="btn btn-primary" onclick="deleteEmployee(' + row.Id + ');">Delete</button>';
                                }
                            },
                            { data: 'Id' },
                            { data: 'Name' },
                            { data: 'Surname' },
                            { data: 'DepartmentText' },
                            { data: 'Email' },
                            { data: 'MobilePhone' },
                            { data: 'WorkPhone' },
                            { data: 'Address' },
                            { data: 'CreatedDateTime' },
                            { data: 'UpdatedDateTime' }
                        ],
                        "createdRow": function (row, data, index) {
                            row.setAttribute("id", "employeerow-" + data.Id);
                        }
                    });
                },
                error: function (jqXhr, textStatus, errorThrown) {
                    swal("Error", errorThrown, "error");
                }
            });
        }
        function editEmployee(id) {
            $.get(EMPLOYEE_URL + '/' + id, function (data) {
                $("#txtId").val(data.Id);
                $("#txtName").val(data.Name);
                $("#txtSurname").val(data.Surname);
                $("#ddlDepartmentId").val(data.DepartmentId);
                $("#txtEmail").val(data.Email);
                $("#txtMobilePhone").val(data.MobilePhone);
                $("#txtWorkPhone").val(data.WorkPhone);
                $("#txtAddress").val(data.Address);
                $("#txtImageUrl").val(data.ImageUrl);
                $("#employeemodal").modal();
            }).fail(function (jqXHR, textStatus, errorThrown) { swal("Error", errorThrown, "error"); });
        }
        function deleteEmployee(id) {
            swal({
                title: "Are you sure?",
                text: "You will not be able to recover this entity.",
                icon: "warning",
                buttons: true,
                dangerMode: true,
            }).then((ok) => {
                if (ok) {
                    $.ajax({
                        url: EMPLOYEE_URL + '/' + id,
                        type: 'DELETE',
                        success: function (jqXhr, textStatus, errorThrown) {
                            var table = $('#employeetable').DataTable();
                            table.row('#employeerow-' + id).remove().draw();
                            swal("Success", "Entity deleted successfully.", "success");
                        },
                        error: function (jqXhr, textStatus, errorThrown) {
                            swal("Error", errorThrown, "error");
                        }
                    });
                }
            });
        }
    </script>
}
```

## The complete list of libman references

```json
{
  "version": "1.0",
  "defaultProvider": "cdnjs",
  "libraries": [
    {
      "library": "datatables@1.10.19",
      "destination": "wwwroot/lib/datatables/"
    },
    {
      "library": "sweetalert@2.1.2",
      "destination": "wwwroot/lib/sweetalert/"
    },
    {
      "library": "jquery@3.4.1",
      "destination": "wwwroot/lib/jquery/"
    },
    {
      "provider": "jsdelivr",
      "library": "bootstrap@4.3.1",
      "destination": "wwwroot/lib/bootstrap/"
    }
  ]
}
```