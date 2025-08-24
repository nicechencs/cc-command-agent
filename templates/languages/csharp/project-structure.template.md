# C#项目结构模板

## 项目架构

### .NET 8 Web API项目结构
```
project-name/
├── src/
│   ├── ProjectName.Api/                # Web API层
│   │   ├── Controllers/                # 控制器
│   │   │   ├── UsersController.cs
│   │   │   └── AuthController.cs
│   │   ├── Middleware/                 # 中间件
│   │   │   ├── ErrorHandlingMiddleware.cs
│   │   │   └── AuthenticationMiddleware.cs
│   │   ├── Extensions/                 # 扩展方法
│   │   │   ├── ServiceCollectionExtensions.cs
│   │   │   └── ApplicationBuilderExtensions.cs
│   │   ├── Filters/                    # 过滤器
│   │   │   └── ValidationFilter.cs
│   │   ├── Program.cs                  # 应用程序入口
│   │   ├── appsettings.json           # 配置文件
│   │   ├── appsettings.Development.json
│   │   └── ProjectName.Api.csproj     # 项目文件
│   ├── ProjectName.Application/        # 应用逻辑层
│   │   ├── Services/                   # 应用服务
│   │   │   ├── IUserService.cs
│   │   │   └── UserService.cs
│   │   ├── DTOs/                       # 数据传输对象
│   │   │   ├── UserDto.cs
│   │   │   └── CreateUserRequest.cs
│   │   ├── Validators/                 # 验证器
│   │   │   └── CreateUserValidator.cs
│   │   ├── Mappers/                    # 对象映射
│   │   │   └── UserMapper.cs
│   │   └── ProjectName.Application.csproj
│   ├── ProjectName.Domain/             # 领域层
│   │   ├── Entities/                   # 实体
│   │   │   ├── User.cs
│   │   │   └── BaseEntity.cs
│   │   ├── ValueObjects/               # 值对象
│   │   │   └── Email.cs
│   │   ├── Repositories/               # 仓储接口
│   │   │   └── IUserRepository.cs
│   │   ├── Events/                     # 领域事件
│   │   │   └── UserCreatedEvent.cs
│   │   └── ProjectName.Domain.csproj
│   └── ProjectName.Infrastructure/     # 基础设施层
│       ├── Data/                       # 数据访问
│       │   ├── ApplicationDbContext.cs
│       │   ├── Configurations/         # EF配置
│       │   │   └── UserConfiguration.cs
│       │   └── Migrations/             # 数据库迁移
│       ├── Repositories/               # 仓储实现
│       │   ├── BaseRepository.cs
│       │   └── UserRepository.cs
│       ├── Services/                   # 外部服务
│       │   ├── EmailService.cs
│       │   └── CacheService.cs
│       └── ProjectName.Infrastructure.csproj
├── tests/
│   ├── ProjectName.UnitTests/          # 单元测试
│   │   ├── Services/
│   │   │   └── UserServiceTests.cs
│   │   ├── Controllers/
│   │   │   └── UsersControllerTests.cs
│   │   └── ProjectName.UnitTests.csproj
│   ├── ProjectName.IntegrationTests/   # 集成测试
│   │   ├── Controllers/
│   │   │   └── UsersControllerIntegrationTests.cs
│   │   ├── TestFixtures/
│   │   │   └── WebApplicationFactory.cs
│   │   └── ProjectName.IntegrationTests.csproj
│   └── ProjectName.TestUtilities/      # 测试工具
│       ├── Builders/                   # 测试数据构建器
│       │   └── UserBuilder.cs
│       └── ProjectName.TestUtilities.csproj
├── docs/                               # 文档
├── scripts/                            # 构建脚本
│   ├── build.ps1
│   └── deploy.ps1
├── .gitignore                          # Git忽略文件
├── .editorconfig                       # 编辑器配置
├── Directory.Build.props               # 全局构建属性
├── ProjectName.sln                     # 解决方案文件
├── README.md                           # 项目说明
└── Dockerfile                          # Docker配置
```

## 项目配置

### 解决方案文件 (ProjectName.sln)
```
Microsoft Visual Studio Solution File, Format Version 12.00
Project("{9A19103F-16F7-4668-BE54-9A1E7A4F7556}") = "ProjectName.Api", "src\ProjectName.Api\ProjectName.Api.csproj", "{GUID}"
EndProject
Project("{9A19103F-16F7-4668-BE54-9A1E7A4F7556}") = "ProjectName.Application", "src\ProjectName.Application\ProjectName.Application.csproj", "{GUID}"
EndProject
Project("{9A19103F-16F7-4668-BE54-9A1E7A4F7556}") = "ProjectName.Domain", "src\ProjectName.Domain\ProjectName.Domain.csproj", "{GUID}"
EndProject
Project("{9A19103F-16F7-4668-BE54-9A1E7A4F7556}") = "ProjectName.Infrastructure", "src\ProjectName.Infrastructure\ProjectName.Infrastructure.csproj", "{GUID}"
EndProject
```

### API项目文件 (ProjectName.Api.csproj)
```xml
<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <GenerateDocumentationFile>true</GenerateDocumentationFile>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.EntityFrameworkCore.Design" Version="8.0.0" />
    <PackageReference Include="Microsoft.AspNetCore.Authentication.JwtBearer" Version="8.0.0" />
    <PackageReference Include="Swashbuckle.AspNetCore" Version="6.5.0" />
    <PackageReference Include="FluentValidation.AspNetCore" Version="11.3.0" />
    <PackageReference Include="AutoMapper.Extensions.Microsoft.DependencyInjection" Version="12.0.1" />
    <PackageReference Include="Serilog.AspNetCore" Version="8.0.0" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\ProjectName.Application\ProjectName.Application.csproj" />
    <ProjectReference Include="..\ProjectName.Infrastructure\ProjectName.Infrastructure.csproj" />
  </ItemGroup>

</Project>
```

### Program.cs (简化版)
```csharp
using ProjectName.Api.Extensions;
using ProjectName.Application;
using ProjectName.Infrastructure;
using Serilog;

var builder = WebApplication.CreateBuilder(args);

// 配置Serilog
builder.Host.UseSerilog((context, configuration) =>
    configuration.ReadFrom.Configuration(context.Configuration));

// 添加服务
builder.Services.AddApiServices();
builder.Services.AddApplicationServices();
builder.Services.AddInfrastructureServices(builder.Configuration);

// 配置CORS
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowOrigin", policy =>
    {
        policy.AllowAnyOrigin()
              .AllowAnyMethod()
              .AllowAnyHeader();
    });
});

var app = builder.Build();

// 配置HTTP请求管道
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();
app.UseCors("AllowOrigin");
app.UseAuthentication();
app.UseAuthorization();

app.MapControllers();

try
{
    Log.Information("Starting web application");
    app.Run();
}
catch (Exception ex)
{
    Log.Fatal(ex, "Application terminated unexpectedly");
}
finally
{
    Log.CloseAndFlush();
}
```

## 编码规范

### 命名约定
- **类名**: PascalCase (UserService, ApplicationDbContext)
- **方法和属性**: PascalCase (GetUserById, UserName)
- **字段**: camelCase，私有字段使用下划线前缀 (_userRepository)
- **常量**: PascalCase (MaxRetryCount, ApiBaseUrl)
- **接口**: 以I开头的PascalCase (IUserService, IRepository)

### 实体示例
```csharp
// Domain/Entities/User.cs
using ProjectName.Domain.Events;

namespace ProjectName.Domain.Entities;

public class User : BaseEntity
{
    public string Email { get; private set; } = null!;
    public string Username { get; private set; } = null!;
    public string PasswordHash { get; private set; } = null!;
    public bool IsActive { get; private set; } = true;

    private User() { } // EF Core

    public User(string email, string username, string passwordHash)
    {
        Email = email;
        Username = username;
        PasswordHash = passwordHash;
        
        AddDomainEvent(new UserCreatedEvent(this));
    }

    public void UpdateEmail(string newEmail)
    {
        Email = newEmail;
        UpdatedAt = DateTime.UtcNow;
    }
}

public abstract class BaseEntity
{
    public Guid Id { get; protected set; } = Guid.NewGuid();
    public DateTime CreatedAt { get; protected set; } = DateTime.UtcNow;
    public DateTime UpdatedAt { get; protected set; } = DateTime.UtcNow;
    
    private readonly List<IDomainEvent> _domainEvents = new();
    public IReadOnlyCollection<IDomainEvent> DomainEvents => _domainEvents.AsReadOnly();

    public void AddDomainEvent(IDomainEvent domainEvent)
    {
        _domainEvents.Add(domainEvent);
    }

    public void ClearDomainEvents()
    {
        _domainEvents.Clear();
    }
}
```

### 服务层示例
```csharp
// Application/Services/UserService.cs
using AutoMapper;
using FluentValidation;
using ProjectName.Application.DTOs;
using ProjectName.Domain.Entities;
using ProjectName.Domain.Repositories;

namespace ProjectName.Application.Services;

public interface IUserService
{
    Task<UserDto> CreateUserAsync(CreateUserRequest request, CancellationToken cancellationToken = default);
    Task<UserDto?> GetUserByIdAsync(Guid id, CancellationToken cancellationToken = default);
    Task<IEnumerable<UserDto>> GetAllUsersAsync(CancellationToken cancellationToken = default);
}

public class UserService : IUserService
{
    private readonly IUserRepository _userRepository;
    private readonly IMapper _mapper;
    private readonly IValidator<CreateUserRequest> _validator;
    private readonly ILogger<UserService> _logger;

    public UserService(
        IUserRepository userRepository,
        IMapper mapper,
        IValidator<CreateUserRequest> validator,
        ILogger<UserService> logger)
    {
        _userRepository = userRepository;
        _mapper = mapper;
        _validator = validator;
        _logger = logger;
    }

    public async Task<UserDto> CreateUserAsync(CreateUserRequest request, CancellationToken cancellationToken = default)
    {
        _logger.LogInformation("Creating new user with email: {Email}", request.Email);

        var validationResult = await _validator.ValidateAsync(request, cancellationToken);
        if (!validationResult.IsValid)
        {
            throw new ValidationException(validationResult.Errors);
        }

        var user = new User(request.Email, request.Username, HashPassword(request.Password));
        
        await _userRepository.AddAsync(user, cancellationToken);
        await _userRepository.SaveChangesAsync(cancellationToken);

        return _mapper.Map<UserDto>(user);
    }

    private static string HashPassword(string password)
    {
        return BCrypt.Net.BCrypt.HashPassword(password);
    }
}
```

## 测试策略

### 单元测试示例 (xUnit)
```csharp
// tests/ProjectName.UnitTests/Services/UserServiceTests.cs
using AutoMapper;
using FluentValidation;
using Microsoft.Extensions.Logging;
using Moq;
using ProjectName.Application.DTOs;
using ProjectName.Application.Services;
using ProjectName.Domain.Entities;
using ProjectName.Domain.Repositories;
using Xunit;

namespace ProjectName.UnitTests.Services;

public class UserServiceTests
{
    private readonly Mock<IUserRepository> _mockUserRepository;
    private readonly Mock<IMapper> _mockMapper;
    private readonly Mock<IValidator<CreateUserRequest>> _mockValidator;
    private readonly Mock<ILogger<UserService>> _mockLogger;
    private readonly UserService _userService;

    public UserServiceTests()
    {
        _mockUserRepository = new Mock<IUserRepository>();
        _mockMapper = new Mock<IMapper>();
        _mockValidator = new Mock<IValidator<CreateUserRequest>>();
        _mockLogger = new Mock<ILogger<UserService>>();

        _userService = new UserService(
            _mockUserRepository.Object,
            _mockMapper.Object,
            _mockValidator.Object,
            _mockLogger.Object);
    }

    [Fact]
    public async Task CreateUserAsync_ValidRequest_ReturnsUserDto()
    {
        // Arrange
        var request = new CreateUserRequest
        {
            Email = "test@example.com",
            Username = "testuser",
            Password = "password123"
        };

        var user = new User(request.Email, request.Username, "hashedpassword");
        var userDto = new UserDto { Id = user.Id, Email = user.Email, Username = user.Username };

        _mockValidator.Setup(v => v.ValidateAsync(request, It.IsAny<CancellationToken>()))
            .ReturnsAsync(new FluentValidation.Results.ValidationResult());

        _mockUserRepository.Setup(r => r.AddAsync(It.IsAny<User>(), It.IsAny<CancellationToken>()))
            .Returns(Task.CompletedTask);

        _mockUserRepository.Setup(r => r.SaveChangesAsync(It.IsAny<CancellationToken>()))
            .ReturnsAsync(1);

        _mockMapper.Setup(m => m.Map<UserDto>(It.IsAny<User>()))
            .Returns(userDto);

        // Act
        var result = await _userService.CreateUserAsync(request);

        // Assert
        Assert.NotNull(result);
        Assert.Equal(request.Email, result.Email);
        Assert.Equal(request.Username, result.Username);
    }
}
```

## 部署配置

### Dockerfile
```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 80
EXPOSE 443

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["src/ProjectName.Api/ProjectName.Api.csproj", "src/ProjectName.Api/"]
COPY ["src/ProjectName.Application/ProjectName.Application.csproj", "src/ProjectName.Application/"]
COPY ["src/ProjectName.Domain/ProjectName.Domain.csproj", "src/ProjectName.Domain/"]
COPY ["src/ProjectName.Infrastructure/ProjectName.Infrastructure.csproj", "src/ProjectName.Infrastructure/"]

RUN dotnet restore "src/ProjectName.Api/ProjectName.Api.csproj"
COPY . .
WORKDIR "/src/src/ProjectName.Api"
RUN dotnet build "ProjectName.Api.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "ProjectName.Api.csproj" -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "ProjectName.Api.dll"]
```

### appsettings.json
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=ProjectNameDB;Trusted_Connection=true;MultipleActiveResultSets=true"
  },
  "JwtSettings": {
    "SecretKey": "your-256-bit-secret-key-here",
    "Issuer": "ProjectName",
    "Audience": "ProjectName-API",
    "ExpirationMinutes": 60
  },
  "AllowedHosts": "*"
}
```

## 性能最佳实践

### 异步编程
- 所有I/O操作使用async/await
- 传递CancellationToken支持取消操作
- 使用ConfigureAwait(false)避免死锁

### Entity Framework优化
- 使用AsNoTracking()进行只读查询
- 实现适当的索引策略
- 使用批量操作处理大数据集
- 配置连接池和命令超时

### 缓存策略
```csharp
// 内存缓存示例
services.AddMemoryCache();
services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = builder.Configuration.GetConnectionString("Redis");
});
```

### 监控和日志
- 使用Serilog进行结构化日志
- 集成Application Insights
- 实现健康检查端点
- 配置性能计数器

---
*此模板适用于.NET 8企业级Web API开发*