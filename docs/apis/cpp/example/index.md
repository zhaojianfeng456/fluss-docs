<!-- Source: https://fluss.apache.org/docs/apis/cpp/example/ -->

# 示例

最小可运行示例：连接到 Fluss、创建表、写入数据并读回。

```cpp
#include <iostream>
#include "fluss.hpp"

int main() {
    // 建立连接
    fluss::Configuration config;
    config.bootstrap_servers = "127.0.0.1:9123";

    fluss::Connection conn;
    fluss::Connection::Create(config, conn);

    fluss::Admin admin;
    conn.GetAdmin(admin);

    // 创建日志表
    fluss::TablePath table_path("fluss", "quickstart_cpp");
    auto schema = fluss::Schema::NewBuilder()
        .AddColumn("id", fluss::DataType::Int())
        .AddColumn("name", fluss::DataType::String())
        .Build();
    auto descriptor = fluss::TableDescriptor::NewBuilder()
        .SetSchema(schema)
        .Build();
    admin.CreateTable(table_path, descriptor, true);

    // 写入数据
    fluss::Table table;
    conn.GetTable(table_path, table);

    fluss::AppendWriter writer;
    table.NewAppend().CreateWriter(writer);

    fluss::GenericRow row;
    row.SetInt32(0, 1);
    row.SetString(1, "hello");
    writer.Append(row);
    writer.Flush();

    // 读取数据
    fluss::LogScanner scanner;
    table.NewScan().CreateLogScanner(scanner);
    auto info = table.GetTableInfo();
    for (int b = 0; b < info.num_buckets; ++b) {
        scanner.Subscribe(b, 0);
    }
    fluss::ScanRecords records;
    scanner.Poll(5000, records);
    for (const auto& rec : records) {
        std::cout << "id=" << rec.row.GetInt32(0)
                  << ", name=" << rec.row.GetString(1) << std::endl;
    }

    return 0;
}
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
