# C++项目结构模板

## 项目架构

### 现代C++项目结构 (CMake)
```
project-name/
├── include/                      # 公共头文件
│   └── project-name/
│       ├── core/                 # 核心模块
│       │   ├── application.hpp
│       │   ├── logger.hpp
│       │   └── config.hpp
│       ├── utils/                # 工具模块
│       │   ├── string_utils.hpp
│       │   ├── file_utils.hpp
│       │   └── math_utils.hpp
│       ├── network/              # 网络模块
│       │   ├── server.hpp
│       │   ├── client.hpp
│       │   └── protocol.hpp
│       └── api.hpp               # 主API头文件
├── src/                          # 源文件
│   ├── core/
│   │   ├── application.cpp
│   │   ├── logger.cpp
│   │   └── config.cpp
│   ├── utils/
│   │   ├── string_utils.cpp
│   │   ├── file_utils.cpp
│   │   └── math_utils.cpp
│   ├── network/
│   │   ├── server.cpp
│   │   ├── client.cpp
│   │   └── protocol.cpp
│   └── main.cpp                  # 主程序入口
├── tests/                        # 测试目录
│   ├── unit/                     # 单元测试
│   │   ├── test_core.cpp
│   │   ├── test_utils.cpp
│   │   └── test_network.cpp
│   ├── integration/              # 集成测试
│   │   └── test_application.cpp
│   ├── benchmark/                # 性能测试
│   │   └── benchmark_main.cpp
│   └── fixtures/                 # 测试数据
│       └── test_data.json
├── examples/                     # 示例代码
│   ├── basic_usage/
│   │   └── main.cpp
│   └── advanced_usage/
│       └── main.cpp
├── docs/                         # 文档
│   ├── api/                      # API文档
│   ├── design/                   # 设计文档
│   └── examples/                 # 使用示例
├── third_party/                  # 第三方依赖
├── scripts/                      # 构建脚本
│   ├── build.sh
│   ├── test.sh
│   ├── format.sh
│   └── install_deps.sh
├── cmake/                        # CMake模块
│   ├── FindGTest.cmake
│   ├── CompilerOptions.cmake
│   └── CodeCoverage.cmake
├── .clang-format                 # 代码格式化配置
├── .clang-tidy                   # 静态分析配置
├── .gitignore                    # Git忽略文件
├── CMakeLists.txt                # 主CMake文件
├── conanfile.txt                 # Conan依赖管理
├── README.md                     # 项目说明
└── Dockerfile                    # Docker配置
```

## 构建配置

### 主CMakeLists.txt
```cmake
cmake_minimum_required(VERSION 3.20)
project(project-name 
    VERSION 1.0.0
    DESCRIPTION "项目描述"
    LANGUAGES CXX)

# C++标准
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# 编译选项
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# 包含CMake模块
list(APPEND CMAKE_MODULE_PATH ${CMAKE_CURRENT_SOURCE_DIR}/cmake)

# 编译器选项
include(cmake/CompilerOptions.cmake)

# 依赖查找
find_package(Threads REQUIRED)
find_package(GTest REQUIRED)

# 包含目录
include_directories(include)

# 库定义
add_library(${PROJECT_NAME} 
    src/core/application.cpp
    src/core/logger.cpp
    src/core/config.cpp
    src/utils/string_utils.cpp
    src/utils/file_utils.cpp
    src/utils/math_utils.cpp
    src/network/server.cpp
    src/network/client.cpp
    src/network/protocol.cpp
)

# 库属性
target_include_directories(${PROJECT_NAME} 
    PUBLIC 
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:include>
    PRIVATE 
        src
)

target_compile_features(${PROJECT_NAME} PUBLIC cxx_std_20)

# 可执行文件
add_executable(${PROJECT_NAME}_app src/main.cpp)
target_link_libraries(${PROJECT_NAME}_app 
    PRIVATE 
        ${PROJECT_NAME}
        Threads::Threads
)

# 测试
enable_testing()
add_subdirectory(tests)

# 示例
add_subdirectory(examples)

# 安装配置
include(GNUInstallDirs)
install(TARGETS ${PROJECT_NAME} ${PROJECT_NAME}_app
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
)

install(DIRECTORY include/ DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})
```

### 编译器选项 (cmake/CompilerOptions.cmake)
```cmake
# 编译器特定选项
if(CMAKE_CXX_COMPILER_ID STREQUAL "GNU" OR CMAKE_CXX_COMPILER_ID STREQUAL "Clang")
    target_compile_options(${PROJECT_NAME} PRIVATE
        -Wall
        -Wextra
        -Wpedantic
        -Werror
        -Wno-unused-parameter
        -Wno-unused-variable
    )
    
    # Debug配置
    target_compile_options(${PROJECT_NAME} PRIVATE
        $<$<CONFIG:Debug>:-g -O0 -fsanitize=address -fsanitize=undefined>
    )
    
    # Release配置
    target_compile_options(${PROJECT_NAME} PRIVATE
        $<$<CONFIG:Release>:-O3 -DNDEBUG>
    )
    
elseif(CMAKE_CXX_COMPILER_ID STREQUAL "MSVC")
    target_compile_options(${PROJECT_NAME} PRIVATE
        /W4
        /WX
        /permissive-
    )
    
    # Debug配置
    target_compile_options(${PROJECT_NAME} PRIVATE
        $<$<CONFIG:Debug>:/Od /Zi>
    )
    
    # Release配置
    target_compile_options(${PROJECT_NAME} PRIVATE
        $<$<CONFIG:Release>:/O2 /DNDEBUG>
    )
endif()
```

## 编码规范

### 命名约定
- **类名**: PascalCase (UserManager, DatabaseConnection)
- **函数/方法**: snake_case (get_user_by_id, process_data)
- **变量**: snake_case (user_count, max_retries)
- **常量**: UPPER_SNAKE_CASE (MAX_BUFFER_SIZE, DEFAULT_TIMEOUT)
- **文件名**: snake_case (user_manager.hpp, database_connection.cpp)
- **命名空间**: snake_case (project_name, core_utils)

### 现代C++最佳实践
```cpp
// include/project-name/core/application.hpp
#pragma once

#include <memory>
#include <string>
#include <vector>
#include <optional>
#include <functional>

namespace project_name::core {

class Application {
public:
    // 构造函数
    explicit Application(std::string name);
    
    // 移动语义
    Application(Application&&) = default;
    Application& operator=(Application&&) = default;
    
    // 禁用拷贝
    Application(const Application&) = delete;
    Application& operator=(const Application&) = delete;
    
    // 析构函数
    ~Application() = default;

    // 核心接口
    void initialize();
    void run();
    void shutdown();
    
    // 配置
    void set_config(const std::string& config_path);
    std::optional<std::string> get_config_value(const std::string& key) const;
    
    // 状态管理
    bool is_running() const noexcept { return running_; }
    const std::string& name() const noexcept { return name_; }

private:
    std::string name_;
    bool running_ = false;
    std::unique_ptr<class Config> config_;
    
    void load_config();
    void setup_logging();
};

// 工厂函数
std::unique_ptr<Application> create_application(const std::string& name);

} // namespace project_name::core
```

### 实现示例
```cpp
// src/core/application.cpp
#include "project-name/core/application.hpp"
#include "project-name/core/config.hpp"
#include "project-name/core/logger.hpp"

#include <stdexcept>
#include <iostream>

namespace project_name::core {

Application::Application(std::string name) 
    : name_(std::move(name))
    , config_(std::make_unique<Config>()) {
    setup_logging();
}

void Application::initialize() {
    Logger::info("Initializing application: {}", name_);
    
    load_config();
    
    // 初始化各个子系统
    // ...
    
    Logger::info("Application initialized successfully");
}

void Application::run() {
    if (running_) {
        throw std::runtime_error("Application is already running");
    }
    
    Logger::info("Starting application: {}", name_);
    running_ = true;
    
    try {
        // 主循环逻辑
        while (running_) {
            // 处理事件、更新状态等
            std::this_thread::sleep_for(std::chrono::milliseconds(16)); // ~60 FPS
        }
    } catch (const std::exception& e) {
        Logger::error("Application error: {}", e.what());
        throw;
    }
    
    Logger::info("Application stopped");
}

void Application::shutdown() {
    Logger::info("Shutting down application: {}", name_);
    running_ = false;
    
    // 清理资源
    // ...
    
    Logger::info("Application shutdown complete");
}

std::unique_ptr<Application> create_application(const std::string& name) {
    return std::make_unique<Application>(name);
}

} // namespace project_name::core
```

## 测试策略

### Google Test单元测试
```cpp
// tests/unit/test_core.cpp
#include <gtest/gtest.h>
#include <gmock/gmock.h>

#include "project-name/core/application.hpp"

namespace project_name::test {

class ApplicationTest : public ::testing::Test {
protected:
    void SetUp() override {
        app_ = core::create_application("test_app");
    }
    
    void TearDown() override {
        if (app_ && app_->is_running()) {
            app_->shutdown();
        }
    }
    
    std::unique_ptr<core::Application> app_;
};

TEST_F(ApplicationTest, CreateApplication) {
    ASSERT_NE(app_, nullptr);
    EXPECT_EQ(app_->name(), "test_app");
    EXPECT_FALSE(app_->is_running());
}

TEST_F(ApplicationTest, InitializeApplication) {
    ASSERT_NO_THROW(app_->initialize());
    EXPECT_FALSE(app_->is_running()); // 初始化后未运行
}

TEST_F(ApplicationTest, RunApplication) {
    app_->initialize();
    
    // 在另一个线程中运行应用
    std::thread app_thread([this]() {
        app_->run();
    });
    
    // 等待一段时间然后关闭
    std::this_thread::sleep_for(std::chrono::milliseconds(100));
    app_->shutdown();
    
    app_thread.join();
    EXPECT_FALSE(app_->is_running());
}

} // namespace project_name::test
```

### 测试CMakeLists.txt
```cmake
# tests/CMakeLists.txt
find_package(GTest REQUIRED)

# 单元测试
add_executable(unit_tests
    unit/test_core.cpp
    unit/test_utils.cpp
    unit/test_network.cpp
)

target_link_libraries(unit_tests
    PRIVATE
        ${PROJECT_NAME}
        GTest::gtest
        GTest::gtest_main
        GTest::gmock
        Threads::Threads
)

# 集成测试
add_executable(integration_tests
    integration/test_application.cpp
)

target_link_libraries(integration_tests
    PRIVATE
        ${PROJECT_NAME}
        GTest::gtest
        GTest::gtest_main
        Threads::Threads
)

# 注册测试
gtest_discover_tests(unit_tests)
gtest_discover_tests(integration_tests)

# 代码覆盖率
if(CMAKE_BUILD_TYPE STREQUAL "Debug")
    include(CodeCoverage)
    append_coverage_compiler_flags()
    
    setup_target_for_coverage_gcovr_html(
        NAME coverage
        EXECUTABLE unit_tests
        DEPENDENCIES unit_tests
    )
endif()
```

## 依赖管理

### Conanfile.txt
```ini
[requires]
fmt/10.1.1
spdlog/1.12.0
nlohmann_json/3.11.2
catch2/3.4.0
benchmark/1.8.3

[generators]
CMakeDeps
CMakeToolchain

[options]
fmt:shared=False
spdlog:shared=False

[imports]
bin, *.dll -> ./bin
bin, *.dylib* -> ./bin
lib, *.dylib* -> ./bin
```

## 代码质量工具

### .clang-format
```yaml
# .clang-format
Language: Cpp
Standard: c++20
BasedOnStyle: Google

IndentWidth: 4
TabWidth: 4
UseTab: Never

ColumnLimit: 100
BreakBeforeBraces: Attach
AllowShortIfStatementsOnASingleLine: false
AllowShortLoopsOnASingleLine: false
AllowShortFunctionsOnASingleLine: Empty

PointerAlignment: Left
ReferenceAlignment: Left

IncludeBlocks: Regroup
SortIncludes: true

NamespaceIndentation: None
```

### .clang-tidy
```yaml
# .clang-tidy
Checks: >
  bugprone-*,
  clang-analyzer-*,
  cppcoreguidelines-*,
  modernize-*,
  performance-*,
  readability-*,
  -modernize-use-trailing-return-type,
  -readability-named-parameter

CheckOptions:
  - key: readability-identifier-naming.ClassCase
    value: CamelCase
  - key: readability-identifier-naming.FunctionCase
    value: lower_case
  - key: readability-identifier-naming.VariableCase
    value: lower_case
  - key: readability-identifier-naming.ConstantCase
    value: UPPER_CASE
```

## 部署配置

### Dockerfile
```dockerfile
# 多阶段构建
FROM ubuntu:22.04 AS builder

# 安装依赖
RUN apt-get update && apt-get install -y \
    build-essential \
    cmake \
    git \
    ninja-build \
    python3-pip \
    && rm -rf /var/lib/apt/lists/*

# 安装Conan
RUN pip3 install conan

WORKDIR /app

# 复制源代码
COPY . .

# 构建
RUN mkdir build && cd build && \
    conan install .. --build=missing && \
    cmake .. -GNinja -DCMAKE_BUILD_TYPE=Release && \
    ninja

# 运行时镜像
FROM ubuntu:22.04 AS runtime

RUN apt-get update && apt-get install -y \
    libstdc++6 \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# 复制可执行文件
COPY --from=builder /app/build/bin/* ./

# 运行应用
CMD ["./project-name_app"]
```

## 性能最佳实践

### 内存管理
- 使用智能指针 (std::unique_ptr, std::shared_ptr)
- RAII原则管理资源
- 避免内存泄漏和悬垂指针
- 使用move语义减少拷贝

### 并发编程
```cpp
#include <thread>
#include <mutex>
#include <condition_variable>
#include <future>
#include <atomic>

class ThreadSafeCounter {
public:
    void increment() {
        std::lock_guard<std::mutex> lock(mutex_);
        ++count_;
    }
    
    int get() const {
        std::lock_guard<std::mutex> lock(mutex_);
        return count_;
    }

private:
    mutable std::mutex mutex_;
    int count_ = 0;
};
```

### 编译优化
- 使用适当的编译器优化级别 (-O2, -O3)
- 启用链接时优化 (LTO)
- 使用Profile-Guided Optimization (PGO)
- 合理使用模板和内联函数

---
*此模板适用于现代C++应用程序和库开发*