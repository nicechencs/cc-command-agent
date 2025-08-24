# PHP项目结构模板

## 项目架构

### Laravel标准项目结构
```
project-name/
├── app/                          # 应用程序核心代码
│   ├── Console/                  # 控制台命令
│   │   ├── Commands/
│   │   │   └── CustomCommand.php
│   │   └── Kernel.php
│   ├── Exceptions/               # 异常处理
│   │   └── Handler.php
│   ├── Http/                     # HTTP层
│   │   ├── Controllers/          # 控制器
│   │   │   ├── Api/              # API控制器
│   │   │   │   ├── AuthController.php
│   │   │   │   └── UserController.php
│   │   │   └── Controller.php    # 基础控制器
│   │   ├── Middleware/           # 中间件
│   │   │   ├── Authenticate.php
│   │   │   └── ApiKeyMiddleware.php
│   │   ├── Requests/             # 表单请求验证
│   │   │   ├── CreateUserRequest.php
│   │   │   └── UpdateUserRequest.php
│   │   ├── Resources/            # API资源
│   │   │   ├── UserResource.php
│   │   │   └── UserCollection.php
│   │   └── Kernel.php
│   ├── Models/                   # Eloquent模型
│   │   ├── User.php
│   │   └── BaseModel.php
│   ├── Providers/                # 服务提供者
│   │   ├── AppServiceProvider.php
│   │   ├── AuthServiceProvider.php
│   │   └── RouteServiceProvider.php
│   ├── Services/                 # 业务逻辑服务
│   │   ├── UserService.php
│   │   └── AuthService.php
│   └── Repositories/             # 数据访问层
│       ├── UserRepository.php
│       └── BaseRepository.php
├── bootstrap/                    # 框架启动文件
│   ├── app.php
│   └── cache/
├── config/                       # 配置文件
│   ├── app.php
│   ├── database.php
│   ├── auth.php
│   └── cors.php
├── database/                     # 数据库相关
│   ├── factories/                # 模型工厂
│   │   └── UserFactory.php
│   ├── migrations/               # 数据库迁移
│   │   └── create_users_table.php
│   └── seeders/                  # 数据填充
│       ├── DatabaseSeeder.php
│       └── UserSeeder.php
├── public/                       # 公共访问目录
│   ├── index.php                 # 入口文件
│   ├── css/
│   ├── js/
│   └── images/
├── resources/                    # 资源文件
│   ├── lang/                     # 语言文件
│   ├── views/                    # 视图文件
│   ├── js/                       # JavaScript资源
│   └── sass/                     # Sass样式文件
├── routes/                       # 路由定义
│   ├── web.php                   # Web路由
│   ├── api.php                   # API路由
│   └── console.php               # 控制台路由
├── storage/                      # 存储目录
│   ├── app/
│   ├── framework/
│   └── logs/
├── tests/                        # 测试目录
│   ├── Feature/                  # 功能测试
│   │   ├── AuthTest.php
│   │   └── UserTest.php
│   ├── Unit/                     # 单元测试
│   │   ├── Services/
│   │   │   └── UserServiceTest.php
│   │   └── Models/
│   │       └── UserTest.php
│   ├── CreatesApplication.php
│   └── TestCase.php
├── vendor/                       # Composer依赖
├── .env.example                  # 环境变量示例
├── .gitignore                    # Git忽略文件
├── .editorconfig                 # 编辑器配置
├── .phpcs.xml                    # PHP CodeSniffer配置
├── .phpunit.xml                  # PHPUnit配置
├── artisan                       # Laravel命令行工具
├── composer.json                 # Composer配置
├── composer.lock                 # 依赖锁定文件
├── README.md                     # 项目说明
└── Dockerfile                    # Docker配置
```

## Composer配置

### composer.json
```json
{
    "name": "company/project-name",
    "type": "project",
    "description": "项目描述",
    "keywords": ["framework", "laravel", "api"],
    "license": "MIT",
    "require": {
        "php": "^8.2",
        "laravel/framework": "^10.0",
        "laravel/sanctum": "^3.3",
        "laravel/tinker": "^2.8",
        "guzzlehttp/guzzle": "^7.2",
        "predis/predis": "^2.0",
        "doctrine/dbal": "^3.0",
        "spatie/laravel-permission": "^6.0",
        "tymon/jwt-auth": "^2.0"
    },
    "require-dev": {
        "fakerphp/faker": "^1.9.1",
        "laravel/pint": "^1.0",
        "laravel/sail": "^1.18",
        "mockery/mockery": "^1.4.4",
        "nunomaduro/collision": "^7.0",
        "phpunit/phpunit": "^10.0",
        "spatie/laravel-ignition": "^2.0",
        "pestphp/pest": "^2.0",
        "pestphp/pest-plugin-laravel": "^2.0"
    },
    "autoload": {
        "psr-4": {
            "App\\": "app/",
            "Database\\Factories\\": "database/factories/",
            "Database\\Seeders\\": "database/seeders/"
        }
    },
    "autoload-dev": {
        "psr-4": {
            "Tests\\": "tests/"
        }
    },
    "scripts": {
        "post-autoload-dump": [
            "Illuminate\\Foundation\\ComposerScripts::postAutoloadDump",
            "@php artisan package:discover --ansi"
        ],
        "post-update-cmd": [
            "@php artisan vendor:publish --tag=laravel-assets --ansi --force"
        ],
        "post-root-package-install": [
            "@php -r \"file_exists('.env') || copy('.env.example', '.env');\""
        ],
        "post-create-project-cmd": [
            "@php artisan key:generate --ansi"
        ],
        "test": "phpunit",
        "test-coverage": "phpunit --coverage-html coverage",
        "pint": "pint",
        "phpstan": "phpstan analyse"
    },
    "extra": {
        "laravel": {
            "dont-discover": []
        }
    },
    "config": {
        "optimize-autoloader": true,
        "preferred-install": "dist",
        "sort-packages": true,
        "allow-plugins": {
            "pestphp/pest-plugin": true,
            "php-http/discovery": true
        }
    },
    "minimum-stability": "stable",
    "prefer-stable": true
}
```

## 编码规范

### 命名约定
- **类名**: PascalCase (UserService, AuthController)
- **方法和变量**: camelCase (getUserById, $userName)
- **常量**: UPPER_SNAKE_CASE (MAX_RETRY_COUNT, API_BASE_URL)
- **文件名**: PascalCase (UserController.php, AuthService.php)
- **数据库表**: snake_case (users, user_profiles)

### 模型示例
```php
<?php
// app/Models/User.php

namespace App\Models;

use Illuminate\Contracts\Auth\MustVerifyEmail;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\SoftDeletes;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Laravel\Sanctum\HasApiTokens;
use Spatie\Permission\Traits\HasRoles;

class User extends Authenticatable implements MustVerifyEmail
{
    use HasApiTokens, HasFactory, Notifiable, SoftDeletes, HasRoles;

    /**
     * The attributes that are mass assignable.
     *
     * @var array<int, string>
     */
    protected $fillable = [
        'name',
        'email',
        'password',
        'email_verified_at',
        'is_active',
    ];

    /**
     * The attributes that should be hidden for serialization.
     *
     * @var array<int, string>
     */
    protected $hidden = [
        'password',
        'remember_token',
    ];

    /**
     * The attributes that should be cast.
     *
     * @var array<string, string>
     */
    protected $casts = [
        'email_verified_at' => 'datetime',
        'password' => 'hashed',
        'is_active' => 'boolean',
    ];

    /**
     * The attributes that should be mutated to dates.
     *
     * @var array
     */
    protected $dates = [
        'created_at',
        'updated_at',
        'deleted_at',
        'email_verified_at',
    ];

    /**
     * Get the user's profile.
     */
    public function profile()
    {
        return $this->hasOne(UserProfile::class);
    }

    /**
     * Get the user's posts.
     */
    public function posts()
    {
        return $this->hasMany(Post::class);
    }

    /**
     * Scope for active users only.
     */
    public function scopeActive($query)
    {
        return $query->where('is_active', true);
    }

    /**
     * Scope for verified users only.
     */
    public function scopeVerified($query)
    {
        return $query->whereNotNull('email_verified_at');
    }
}
```

### 服务层示例
```php
<?php
// app/Services/UserService.php

namespace App\Services;

use App\Models\User;
use App\Repositories\UserRepository;
use Illuminate\Database\Eloquent\Collection;
use Illuminate\Pagination\LengthAwarePaginator;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Facades\Log;
use Illuminate\Validation\ValidationException;

class UserService
{
    public function __construct(
        private UserRepository $userRepository
    ) {}

    /**
     * Get all users with pagination.
     */
    public function getAllUsers(int $perPage = 15): LengthAwarePaginator
    {
        return $this->userRepository->paginate($perPage);
    }

    /**
     * Get user by ID.
     */
    public function getUserById(int $id): User
    {
        $user = $this->userRepository->find($id);
        
        if (!$user) {
            throw new \Exception('User not found');
        }
        
        return $user;
    }

    /**
     * Create a new user.
     */
    public function createUser(array $data): User
    {
        Log::info('Creating new user', ['email' => $data['email']]);

        // Check if email already exists
        if ($this->userRepository->findByEmail($data['email'])) {
            throw ValidationException::withMessages([
                'email' => ['The email has already been taken.']
            ]);
        }

        $data['password'] = Hash::make($data['password']);
        $data['is_active'] = $data['is_active'] ?? true;

        $user = $this->userRepository->create($data);

        Log::info('User created successfully', ['user_id' => $user->id]);

        return $user;
    }

    /**
     * Update user.
     */
    public function updateUser(int $id, array $data): User
    {
        $user = $this->getUserById($id);

        // Hash password if provided
        if (isset($data['password'])) {
            $data['password'] = Hash::make($data['password']);
        }

        $updatedUser = $this->userRepository->update($user, $data);

        Log::info('User updated successfully', ['user_id' => $user->id]);

        return $updatedUser;
    }

    /**
     * Delete user (soft delete).
     */
    public function deleteUser(int $id): bool
    {
        $user = $this->getUserById($id);
        
        $result = $this->userRepository->delete($user);

        Log::info('User deleted successfully', ['user_id' => $user->id]);

        return $result;
    }

    /**
     * Activate user.
     */
    public function activateUser(int $id): User
    {
        return $this->updateUser($id, ['is_active' => true]);
    }

    /**
     * Deactivate user.
     */
    public function deactivateUser(int $id): User
    {
        return $this->updateUser($id, ['is_active' => false]);
    }

    /**
     * Get active users only.
     */
    public function getActiveUsers(): Collection
    {
        return $this->userRepository->getActive();
    }
}
```

### 控制器示例
```php
<?php
// app/Http/Controllers/Api/UserController.php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Http\Requests\CreateUserRequest;
use App\Http\Requests\UpdateUserRequest;
use App\Http\Resources\UserResource;
use App\Http\Resources\UserCollection;
use App\Services\UserService;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;
use Illuminate\Http\Response;

class UserController extends Controller
{
    public function __construct(
        private UserService $userService
    ) {
        $this->middleware('auth:sanctum');
        $this->middleware('permission:view-users')->only(['index', 'show']);
        $this->middleware('permission:create-users')->only('store');
        $this->middleware('permission:edit-users')->only('update');
        $this->middleware('permission:delete-users')->only('destroy');
    }

    /**
     * Display a listing of users.
     */
    public function index(Request $request): UserCollection
    {
        $perPage = $request->input('per_page', 15);
        $users = $this->userService->getAllUsers($perPage);

        return new UserCollection($users);
    }

    /**
     * Store a newly created user.
     */
    public function store(CreateUserRequest $request): JsonResponse
    {
        try {
            $user = $this->userService->createUser($request->validated());

            return response()->json([
                'message' => 'User created successfully',
                'data' => new UserResource($user)
            ], Response::HTTP_CREATED);

        } catch (\Exception $e) {
            return response()->json([
                'message' => 'Failed to create user',
                'error' => $e->getMessage()
            ], Response::HTTP_INTERNAL_SERVER_ERROR);
        }
    }

    /**
     * Display the specified user.
     */
    public function show(int $id): JsonResponse
    {
        try {
            $user = $this->userService->getUserById($id);

            return response()->json([
                'data' => new UserResource($user)
            ]);

        } catch (\Exception $e) {
            return response()->json([
                'message' => 'User not found'
            ], Response::HTTP_NOT_FOUND);
        }
    }

    /**
     * Update the specified user.
     */
    public function update(UpdateUserRequest $request, int $id): JsonResponse
    {
        try {
            $user = $this->userService->updateUser($id, $request->validated());

            return response()->json([
                'message' => 'User updated successfully',
                'data' => new UserResource($user)
            ]);

        } catch (\Exception $e) {
            return response()->json([
                'message' => 'Failed to update user',
                'error' => $e->getMessage()
            ], Response::HTTP_INTERNAL_SERVER_ERROR);
        }
    }

    /**
     * Remove the specified user.
     */
    public function destroy(int $id): JsonResponse
    {
        try {
            $this->userService->deleteUser($id);

            return response()->json([
                'message' => 'User deleted successfully'
            ]);

        } catch (\Exception $e) {
            return response()->json([
                'message' => 'Failed to delete user',
                'error' => $e->getMessage()
            ], Response::HTTP_INTERNAL_SERVER_ERROR);
        }
    }
}
```

## 测试策略

### PHPUnit配置 (phpunit.xml)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<phpunit xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:noNamespaceSchemaLocation="vendor/phpunit/phpunit/phpunit.xsd"
         bootstrap="vendor/autoload.php"
         colors="true">
    <testsuites>
        <testsuite name="Unit">
            <directory>tests/Unit</directory>
        </testsuite>
        <testsuite name="Feature">
            <directory>tests/Feature</directory>
        </testsuite>
    </testsuites>
    <source>
        <include>
            <directory>app</directory>
        </include>
    </source>
    <php>
        <env name="APP_ENV" value="testing"/>
        <env name="BCRYPT_ROUNDS" value="4"/>
        <env name="CACHE_DRIVER" value="array"/>
        <env name="DB_CONNECTION" value="sqlite"/>
        <env name="DB_DATABASE" value=":memory:"/>
        <env name="MAIL_MAILER" value="array"/>
        <env name="QUEUE_CONNECTION" value="sync"/>
        <env name="SESSION_DRIVER" value="array"/>
        <env name="TELESCOPE_ENABLED" value="false"/>
    </php>
</phpunit>
```

### 单元测试示例
```php
<?php
// tests/Unit/Services/UserServiceTest.php

namespace Tests\Unit\Services;

use App\Models\User;
use App\Repositories\UserRepository;
use App\Services\UserService;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Validation\ValidationException;
use Mockery;
use Tests\TestCase;

class UserServiceTest extends TestCase
{
    use RefreshDatabase;

    private UserService $userService;
    private $userRepository;

    protected function setUp(): void
    {
        parent::setUp();
        
        $this->userRepository = Mockery::mock(UserRepository::class);
        $this->userService = new UserService($this->userRepository);
    }

    public function test_create_user_successfully(): void
    {
        // Arrange
        $userData = [
            'name' => 'John Doe',
            'email' => 'john@example.com',
            'password' => 'password123'
        ];

        $expectedUser = new User($userData);
        $expectedUser->id = 1;

        $this->userRepository
            ->shouldReceive('findByEmail')
            ->with($userData['email'])
            ->once()
            ->andReturn(null);

        $this->userRepository
            ->shouldReceive('create')
            ->once()
            ->andReturn($expectedUser);

        // Act
        $result = $this->userService->createUser($userData);

        // Assert
        $this->assertInstanceOf(User::class, $result);
        $this->assertEquals($userData['email'], $result->email);
    }

    public function test_create_user_with_existing_email_throws_exception(): void
    {
        // Arrange
        $userData = [
            'name' => 'John Doe',
            'email' => 'existing@example.com',
            'password' => 'password123'
        ];

        $existingUser = new User($userData);

        $this->userRepository
            ->shouldReceive('findByEmail')
            ->with($userData['email'])
            ->once()
            ->andReturn($existingUser);

        // Act & Assert
        $this->expectException(ValidationException::class);
        $this->userService->createUser($userData);
    }

    protected function tearDown(): void
    {
        Mockery::close();
        parent::tearDown();
    }
}
```

### 功能测试示例
```php
<?php
// tests/Feature/UserTest.php

namespace Tests\Feature;

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Foundation\Testing\WithFaker;
use Laravel\Sanctum\Sanctum;
use Tests\TestCase;

class UserTest extends TestCase
{
    use RefreshDatabase, WithFaker;

    public function test_authenticated_user_can_get_users_list(): void
    {
        // Arrange
        $user = User::factory()->create();
        Sanctum::actingAs($user, ['*']);
        
        User::factory(5)->create();

        // Act
        $response = $this->getJson('/api/users');

        // Assert
        $response->assertStatus(200)
                ->assertJsonStructure([
                    'data' => [
                        '*' => [
                            'id',
                            'name',
                            'email',
                            'created_at',
                            'updated_at'
                        ]
                    ],
                    'links',
                    'meta'
                ]);
    }

    public function test_authenticated_user_can_create_user(): void
    {
        // Arrange
        $admin = User::factory()->create();
        Sanctum::actingAs($admin, ['*']);

        $userData = [
            'name' => $this->faker->name,
            'email' => $this->faker->unique()->safeEmail,
            'password' => 'password123',
            'password_confirmation' => 'password123'
        ];

        // Act
        $response = $this->postJson('/api/users', $userData);

        // Assert
        $response->assertStatus(201)
                ->assertJsonStructure([
                    'message',
                    'data' => [
                        'id',
                        'name',
                        'email',
                        'created_at',
                        'updated_at'
                    ]
                ]);

        $this->assertDatabaseHas('users', [
            'email' => $userData['email'],
            'name' => $userData['name']
        ]);
    }

    public function test_unauthenticated_user_cannot_access_users(): void
    {
        // Act
        $response = $this->getJson('/api/users');

        // Assert
        $response->assertStatus(401);
    }
}
```

## 部署配置

### Dockerfile
```dockerfile
FROM php:8.2-fpm

# 安装系统依赖
RUN apt-get update && apt-get install -y \
    git \
    curl \
    libpng-dev \
    libonig-dev \
    libxml2-dev \
    zip \
    unzip \
    libpq-dev \
    && docker-php-ext-install pdo_mysql pdo_pgsql mbstring exif pcntl bcmath gd

# 安装Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# 设置工作目录
WORKDIR /var/www

# 复制项目文件
COPY . .

# 安装PHP依赖
RUN composer install --no-dev --optimize-autoloader

# 设置权限
RUN chown -R www-data:www-data /var/www \
    && chmod -R 755 /var/www/storage

# 暴露端口
EXPOSE 9000

CMD ["php-fpm"]
```

### 环境配置 (.env.example)
```env
APP_NAME=Laravel
APP_ENV=production
APP_KEY=
APP_DEBUG=false
APP_URL=http://localhost

LOG_CHANNEL=stack
LOG_DEPRECATIONS_CHANNEL=null
LOG_LEVEL=debug

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=root
DB_PASSWORD=

BROADCAST_DRIVER=log
CACHE_DRIVER=redis
FILESYSTEM_DISK=local
QUEUE_CONNECTION=redis
SESSION_DRIVER=redis
SESSION_LIFETIME=120

REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

MAIL_MAILER=smtp
MAIL_HOST=mailpit
MAIL_PORT=1025
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null
MAIL_FROM_ADDRESS="hello@example.com"
MAIL_FROM_NAME="${APP_NAME}"

JWT_SECRET=your-secret-key
JWT_TTL=60

SANCTUM_STATEFUL_DOMAINS=localhost,127.0.0.1
```

## 性能最佳实践

### 缓存策略
```php
// 查询缓存
$users = Cache::remember('users.active', 3600, function () {
    return User::active()->get();
});

// 配置缓存
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

### 数据库优化
- 使用数据库索引
- 实现查询缓存
- 使用Eloquent关系预加载
- 分页处理大数据集

### 生产环境优化
```bash
# Composer优化
composer install --optimize-autoloader --no-dev

# Laravel优化
php artisan config:cache
php artisan route:cache
php artisan view:cache
php artisan event:cache

# OPcache启用
php artisan optimize
```

---
*此模板适用于Laravel PHP现代Web应用开发*