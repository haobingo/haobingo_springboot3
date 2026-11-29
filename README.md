# haobingo_springboot3

基于 Java 21、Spring Boot 3.2.2 和 Vue 3 的前后端分离脚手架。后端采用 Maven 多模块结构，前端由 Vite 驱动。当前包含后端启动入口、通用响应类型、Vue 起始页面和数据库脚本。

## 项目结构

| 路径 | 用途 |
| --- | --- |
| [`haobingo_start`](./haobingo_start) | Spring Boot 启动模块 |
| [`haobingo_common`](./haobingo_common) | 通用 HTTP 状态、响应对象和业务异常 |
| [`haobingo_authentication`](./haobingo_authentication) | 认证模块的 Maven 定义 |
| [`haobingo_support`](./haobingo_support) | 基础设施模块的 Maven 定义 |
| [`haobingo_frontend`](./haobingo_frontend) | Vue 3、Vue Router 和 Pinia 前端骨架 |
| [`sql/haobingo_springboot3.sql`](./sql/haobingo_springboot3.sql) | MySQL 数据库脚本 |

## 本地开发

### 后端

安装 JDK 21 和 Maven，从仓库根目录编译启动模块。

```sh
mvn -pl haobingo_start -am compile
```

在 IDE 中导入仓库根目录的 `pom.xml`，选择 JDK 21，再运行 `haobingo_start` 模块下的 `space.haobingo.StartApplication`。

### 前端

安装 Node.js 和 npm，从仓库根目录执行以下命令。浏览器访问 Vite 在终端打印的开发地址。

```sh
cd haobingo_frontend
npm install
npm run dev
```

在同一目录运行 `npm run build` 可生成前端构建产物。

## 当前进度

父工程统一管理 Spring Security、JWT、MySQL 和 Redis 等依赖版本。认证流程、业务接口和数据库连接待接入。
