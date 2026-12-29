<!-- Source: https://fluss.apache.org/docs/apis/cpp/installation/ -->

# 安装

C++ 绑定目前尚未作为软件包发布，您需要从源码构建。

**前置条件：** CMake 3.22+、C++17 编译器、Rust 1.85+、Apache Arrow C++ 库

```bash
git clone https://github.com/apache/fluss.git
cd fluss/fluss-rust
```

安装依赖：

```bash
# macOS
brew install cmake arrow

# Ubuntu/Debian
sudo apt-get install cmake libarrow-dev
```

如果包管理器中无法获取 Arrow，请从源码构建：

```bash
git clone https://github.com/apache/arrow.git
cd arrow/cpp
cmake -B build -DARROW_BUILD_SHARED=ON
cmake --build build
sudo cmake --install build
```

构建 C++ 绑定：

```bash
cd bindings/cpp
mkdir -p build && cd build

# Debug 模式
cmake ..

# 或 Release 模式
cmake -DCMAKE_BUILD_TYPE=Release ..

# 构建
cmake --build .
```

构建完成后将生成：

- `libfluss_cpp.a`（静态库）
- `fluss_cpp_example`（示例可执行文件）
- `include/` 目录下的头文件

## 集成到您的项目

**方式 1：CMake FetchContent**

```cmake
include(FetchContent)
FetchContent_Declare(
    fluss-cpp
    GIT_REPOSITORY https://github.com/apache/fluss.git
    SOURCE_SUBDIR fluss-rust/bindings/cpp
)
FetchContent_MakeAvailable(fluss-cpp)

target_link_libraries(your_target PRIVATE fluss_cpp)
```

**方式 2：手动集成**

复制构建产物并配置 CMake：

```cmake
find_package(Arrow REQUIRED)

add_library(fluss_cpp STATIC IMPORTED)
set_target_properties(fluss_cpp PROPERTIES
    IMPORTED_LOCATION ${CMAKE_SOURCE_DIR}/lib/libfluss_cpp.a
    INTERFACE_INCLUDE_DIRECTORIES ${CMAKE_SOURCE_DIR}/include
)

target_link_libraries(your_target
    PRIVATE
    fluss_cpp
    Arrow::arrow_shared
    ${CMAKE_DL_LIBS}
    Threads::Threads
)

# 在 macOS 上，还需链接以下框架
if(APPLE)
    target_link_libraries(your_target PRIVATE
        "-framework CoreFoundation"
        "-framework Security"
    )
endif()
```

**方式 3：子目录集成**

```cmake
add_subdirectory(vendor/fluss-rust/bindings/cpp)
target_link_libraries(your_target PRIVATE fluss_cpp)
```

产品

- [文档](https://fluss.apache.org/docs/quickstart/flink/)
- [快速开始](https://fluss.apache.org/docs/quickstart/flink/)
- [路线图](https://fluss.apache.org/roadmap/)
- [下载](https://fluss.apache.org/downloads/)
- [博客](https://fluss.apache.org/blog/)
社区

- [用户案例](https://fluss.apache.org/user-stories/)
- [GitHub](https://github.com/apache/fluss)
- [Slack](https://join.slack.com/t/apache-fluss/shared_invite/zt-473vgmvjr-cmIma~_iAA4cN02o5u2pDQ)
- [欢迎加入](https://fluss.apache.org/community/welcome/)
- [参与贡献](https://fluss.apache.org/community/welcome/)
资源

- [技术演讲](https://fluss.apache.org/learn/talks/)
- [视频](https://fluss.apache.org/learn/videos/)
- [Issues](https://github.com/apache/fluss/issues)
- [版本发布](https://github.com/apache/fluss/releases)
Apache

- [基金会](https://www.apache.org/)
- [许可证](https://www.apache.org/licenses/)
- [活动](https://events.apache.org)
- [捐赠](https://www.apache.org/foundation/sponsorship.html)
- [赞助商](https://www.apache.org/foundation/thanks.html)
- [安全](https://www.apache.org/security/)
- [隐私政策](https://privacy.apache.org/policies/privacy-policy-public.html)

Copyright © 2026 The Apache Software Foundation, Licensed under the Apache License, Version 2.0.

Apache、Apache 项目名称及羽毛徽标是 Apache Software Foundation 在美国和/或其他国家/地区的注册商标或商标。文中提及的所有其他商标均归其各自所有者所有。
