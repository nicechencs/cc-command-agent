# Java项目结构模板

## 项目架构

### Spring Boot标准项目结构
```
project-name/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/company/project/
│   │   │       ├── ProjectApplication.java     # 主启动类
│   │   │       ├── config/                     # 配置类
│   │   │       │   ├── DatabaseConfig.java
│   │   │       │   ├── SecurityConfig.java
│   │   │       │   └── WebConfig.java
│   │   │       ├── controller/                 # 控制器层
│   │   │       │   ├── UserController.java
│   │   │       │   └── AuthController.java
│   │   │       ├── service/                    # 服务层
│   │   │       │   ├── UserService.java
│   │   │       │   └── impl/
│   │   │       │       └── UserServiceImpl.java
│   │   │       ├── repository/                 # 数据访问层
│   │   │       │   ├── UserRepository.java
│   │   │       │   └── custom/
│   │   │       ├── entity/                     # 实体类
│   │   │       │   ├── User.java
│   │   │       │   └── BaseEntity.java
│   │   │       ├── dto/                        # 数据传输对象
│   │   │       │   ├── UserDto.java
│   │   │       │   └── request/
│   │   │       │       └── CreateUserRequest.java
│   │   │       ├── exception/                  # 异常处理
│   │   │       │   ├── GlobalExceptionHandler.java
│   │   │       │   └── BusinessException.java
│   │   │       └── util/                       # 工具类
│   │   │           ├── DateUtil.java
│   │   │           └── ValidationUtil.java
│   │   └── resources/
│   │       ├── application.yml                 # 主配置文件
│   │       ├── application-dev.yml             # 开发环境配置
│   │       ├── application-prod.yml            # 生产环境配置
│   │       ├── static/                         # 静态资源
│   │       ├── templates/                      # 模板文件
│   │       └── db/migration/                   # 数据库迁移脚本
│   └── test/
│       ├── java/
│       │   └── com/company/project/
│       │       ├── controller/                 # 控制器测试
│       │       ├── service/                    # 服务层测试
│       │       ├── repository/                 # 数据访问层测试
│       │       └── integration/                # 集成测试
│       └── resources/
│           ├── application-test.yml            # 测试配置
│           └── testdata/                       # 测试数据
├── target/                                     # 构建输出目录
├── docs/                                       # 项目文档
├── scripts/                                    # 部署脚本
├── .gitignore                                  # Git忽略文件
├── pom.xml                                     # Maven配置
├── README.md                                   # 项目说明
└── Dockerfile                                  # Docker配置
```

## Maven配置

### pom.xml
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.0</version>
        <relativePath/>
    </parent>
    
    <groupId>com.company</groupId>
    <artifactId>project-name</artifactId>
    <version>1.0.0</version>
    <packaging>jar</packaging>
    
    <name>项目名称</name>
    <description>项目描述</description>
    
    <properties>
        <java.version>17</java.version>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
    </properties>
    
    <dependencies>
        <!-- Spring Boot Starters -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>
        
        <!-- Database -->
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
            <scope>runtime</scope>
        </dependency>
        
        <!-- Testing -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
    
    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
            <plugin>
                <groupId>org.jacoco</groupId>
                <artifactId>jacoco-maven-plugin</artifactId>
                <version>0.8.8</version>
                <executions>
                    <execution>
                        <goals>
                            <goal>prepare-agent</goal>
                        </goals>
                    </execution>
                    <execution>
                        <id>report</id>
                        <phase>test</phase>
                        <goals>
                            <goal>report</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
```

## 应用配置

### application.yml
```yaml
server:
  port: 8080
  servlet:
    context-path: /api

spring:
  application:
    name: project-name
  
  datasource:
    url: jdbc:mysql://localhost:3306/database_name
    username: ${DB_USERNAME:root}
    password: ${DB_PASSWORD:password}
    driver-class-name: com.mysql.cj.jdbc.Driver
  
  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: false
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQL8Dialect
        format_sql: true
  
  security:
    jwt:
      secret: ${JWT_SECRET:default-secret}
      expiration: 86400000

logging:
  level:
    com.company.project: INFO
    org.springframework.security: DEBUG
  pattern:
    console: "%d{yyyy-MM-dd HH:mm:ss} - %msg%n"
    file: "%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n"
  file:
    name: logs/application.log

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
  endpoint:
    health:
      show-details: when-authorized
```

## 编码规范

### 命名约定
- **类名**: PascalCase (UserService, DatabaseConfig)
- **方法和变量**: camelCase (getUserById, userName)
- **常量**: UPPER_SNAKE_CASE (MAX_RETRY_COUNT, API_BASE_URL)
- **包名**: 小写字母 (com.company.project.service)

### 代码结构
```java
// 实体类示例
@Entity
@Table(name = "users")
@Data
@NoArgsConstructor
@AllArgsConstructor
public class User extends BaseEntity {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false, unique = true)
    @Email
    private String email;
    
    @Column(nullable = false)
    @NotBlank
    private String username;
    
    @Column(nullable = false)
    @JsonIgnore
    private String password;
}

// 服务层示例
@Service
@Transactional
@Slf4j
public class UserServiceImpl implements UserService {
    
    private final UserRepository userRepository;
    
    public UserServiceImpl(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
    
    @Override
    public UserDto createUser(CreateUserRequest request) {
        log.info("Creating new user with email: {}", request.getEmail());
        
        User user = User.builder()
            .email(request.getEmail())
            .username(request.getUsername())
            .password(passwordEncoder.encode(request.getPassword()))
            .build();
        
        User savedUser = userRepository.save(user);
        return userMapper.toDto(savedUser);
    }
}
```

## 测试策略

### JUnit 5测试配置
```java
@SpringBootTest
@Testcontainers
@TestPropertySource(properties = {
    "spring.datasource.url=jdbc:tc:mysql:8.0:///testdb"
})
class UserServiceTest {
    
    @Container
    static MySQLContainer<?> mysql = new MySQLContainer<>("mysql:8.0")
            .withDatabaseName("testdb")
            .withUsername("test")
            .withPassword("test");
    
    @Autowired
    private UserService userService;
    
    @Test
    @DisplayName("Should create user successfully")
    void shouldCreateUserSuccessfully() {
        // Given
        CreateUserRequest request = new CreateUserRequest();
        request.setEmail("test@example.com");
        request.setUsername("testuser");
        
        // When
        UserDto result = userService.createUser(request);
        
        // Then
        assertThat(result.getEmail()).isEqualTo("test@example.com");
        assertThat(result.getId()).isNotNull();
    }
}
```

## 部署配置

### Dockerfile
```dockerfile
FROM openjdk:17-jdk-slim

WORKDIR /app

COPY target/*.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

### 环境变量
```bash
# 数据库配置
DB_USERNAME=admin
DB_PASSWORD=secretpassword
DB_URL=jdbc:mysql://mysql:3306/production_db

# 安全配置
JWT_SECRET=your-256-bit-secret

# 应用配置
SPRING_PROFILES_ACTIVE=prod
LOGGING_LEVEL_ROOT=WARN
```

## 性能最佳实践

### JVM调优
```bash
# 生产环境JVM参数
JAVA_OPTS="-Xms512m -Xmx2g -XX:+UseG1GC -XX:+UseCompressedOops"
```

### 数据库优化
- 使用连接池 (HikariCP)
- 实现适当的索引策略
- 使用缓存 (Redis/Caffeine)
- 分页查询大数据集

### 监控和日志
- 集成Micrometer进行指标收集
- 使用Logback进行结构化日志
- 实现健康检查端点
- 配置应用性能监控(APM)

---
*此模板适用于Spring Boot企业级应用开发*