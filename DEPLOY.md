# 点点商城管理系统 — 完整部署文档

## 一、使用（运行）环境一览

| 组件 | 版本 | 说明 |
|---|---|---|
| 操作系统 | Windows 11 / 10 | 开发与部署均为 Windows 环境 |
| JDK | 1.8.0\_181（≥1.8，≤11） | **不可用 JDK 17+**——MyBatis 不兼容 |
| Maven | 3.6+（IDEA 内置） | 多模块依赖管理，pom.xml 已配阿里云镜像 |
| MySQL | 8.0.46 | 业务库 ry，字符集 utf8mb4，root 密码 111111 |
| Redis | 6.x / 7.x（Windows 版） | 端口 6379，无密码；用于 JWT Token 缓存与数据字典缓存 |
| Node.js | 22.22.2 | 管理后台前端（Vue2 + vue-cli 4）与 H5 移动端（uni-app + vite）均需 |
| 开发工具 | IntelliJ IDEA 2023+ | 运行后端 Spring Boot 与前后端项目 |

### 端口占用

| 端口 | 服务 | 说明 |
|---|---|---|
| 8080 | Spring Boot 后端 | 提供 RESTful API + Swagger + Druid 监控 |
| 8099 | 管理后台前端（Vue） | vue-cli-service serve，开发模式下代理 /dev-api → 8080 |
| 3306 | MySQL 数据库 | 默认端口 |
| 6379 | Redis 缓存 | 默认端口 |

### 项目目录结构

```
project1/
├── serve/
│   └── RuoYi-Mall/               ← 后端（Spring Boot 多模块 Maven）
│       ├── ruoyi-admin/          ← 启动模块（RuoYiApplication.java）
│       ├── ruoyi-mall/           ← 商城业务（com.cyl.*）
│       ├── ruoyi-framework/      ← 框架配置（Security、Druid 等）
│       └── sql/                  ← 数据库脚本
├── serve-vue/
│   └── ruoyi-mall-vue/           ← 管理后台前端（Vue2 + Element UI）
├── h5-app/
│   └── ruoyi-mall-uniapp/        ← 移动端前端（uni-app + Vue3）
└── DEPLOY.md                     ← 本文档
```

---

## 二、部署过程

### 2.1 安装 MySQL 8.x

下载地址：https://dev.mysql.com/downloads/installer/

安装关键点：
- 类型选 **Development Computer**
- 端口 **3306**（默认）
- 认证方式 **Use Strong Password Encryption**
- root 密码设为 `111111`

安装完成后，用 MySQL Workbench 或命令行创建数据库并导入 SQL：

```sql
-- 创建数据库
CREATE DATABASE IF NOT EXISTS ry
  DEFAULT CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;

-- 导入基础数据（表结构 + 初始数据）
USE ry;
SOURCE C:/Users/SD/Desktop/project1/serve/RuoYi-Mall/sql/数据和结构.sql;

-- 导入行政区划数据（约 7MB）
SOURCE C:/Users/SD/Desktop/project1/serve/RuoYi-Mall/sql/address.sql;
```

> **重要**：导入后需关闭 MySQL 8.0 的 `only_full_group_by` 模式。此模式与项目 SQL 写法冲突，首页统计报表会报错。
>
> ```sql
> SET GLOBAL sql_mode = 'STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION';
> ```
> 同时修改 `C:\ProgramData\MySQL\MySQL Server 8.0\my.ini` 第 117 行，移除 `ONLY_FULL_GROUP_BY`，确保 MySQL 重启后永久生效。

### 2.2 安装 Redis

**Windows 推荐 Memurai**（下载 https://www.memurai.com/get-memurai），安装后自动作为 Windows 服务运行。

验证：`redis-cli ping` ——返回 `PONG` 即为正常。

### 2.3 安装 Node.js

本项目已使用 Node 22.22.2 验证通过。安装后验证：

```bash
node -v   # v22.22.2
npm -v    # 10.x
```

### 2.4 部署后端（serve/RuoYi-Mall）

1. **IDEA 导入项目**：File → Open → 选择 `C:\Users\SD\Desktop\project1\serve\RuoYi-Mall`，IDEA 自动识别为 Maven 项目，等待依赖下载完成。

2. **配置 JDK**：File → Project Structure → Project SDK 选 **JDK 1.8**。

3. **安装 Lombok 插件**：Settings → Plugins → 搜索 Lombok → 安装。

4. **开启注解处理**：Settings → Build… → Compiler → Annotation Processors → 勾选 **Enable annotation processing**。

5. **修改配置**——共三处：

   - `ruoyi-admin/src/main/resources/application-druid.yml`：填写 MySQL 密码（`111111`）和 Redis 连接（`127.0.0.1:6379`）
   - `ruoyi-admin/src/main/resources/logback.xml`：日志路径改为 `C:/ruoyi/logs/mall`
   - 创建上传目录：`mkdir -p C:/ruoyi/uploadPath`

6. **启动**：打开 `com.ruoyi.RuoYiApplication` → 点击绿色三角 ▶️。控制台出现 `Started RuoYiApplication` 即启动成功。

7. **验证**：
   - 访问 http://localhost:8080 → 有响应即为正常
   - Swagger 文档：http://localhost:8080/swagger-ui/index.html
   - Druid 监控台：http://localhost:8080/druid（账号 `druid` / 密码 `diandian123`）

### 2.5 部署管理后台前端（serve-vue）

1. **进入项目并安装依赖**：

```bash
cd C:\Users\SD\Desktop\project1\serve-vue\ruoyi-mall-vue
npm install
```

2. **配置接口代理**——`.env.development` 文件：

```env
VUE_APP_BASE_API = '/dev-api'
```

> `vue.config.js` 中已配置 `/dev-api` 代理 → `http://localhost:8080`，前端请求自动转发到后端。

3. **启动**：

```bash
npm run dev
```

> `package.json` 中已内置 `cross-env` 与 `NODE_OPTIONS=--openssl-legacy-provider`，解决 Node 17+ 与 webpack 4 的 OpenSSL 兼容问题，无需手动设置环境变量。

4. **验证**：浏览器访问 http://localhost:8099 → 看到登录页。用 `admin` / `admin123`  +  验证码登录。

### 2.6 部署 H5 移动端（h5-app）

1. **进入项目并安装依赖**：

```bash
cd C:\Users\SD\Desktop\project1\h5-app\ruoyi-mall-uniapp
npm install
```

2. **配置接口地址**——`.env` 文件：

```env
SHOPRO_DEV_BASE_URL = http://localhost:8080
```

3. **启动**：

```bash
npm run dev:h5
```

4. **验证**：浏览器访问 http://localhost:3000 → 看到商城 H5 首页。

---

## 三、完整启动顺序

```
步骤 1  确保 MySQL 服务已启动（端口 3306）
步骤 2  确保 Redis 服务已启动（端口 6379）
步骤 3  启动后端 RuoYiApplication（端口 8080）
步骤 4  启动管理后台 npm run dev（端口 8099）
步骤 5  启动 H5 移动端 npm run dev:h5（端口 3000）
```

**关键原则**：后端必须先启动，前端才能正常联调。

---

## 四、默认账号一览

| 系统 | 地址 | 用户名 | 密码 | 说明 |
|---|---|---|---|---|
| 管理后台 | http://localhost:8099 | `admin` | `admin123` | 超级管理员（需验证码） |
| Druid 监控台 | http://localhost:8080/druid | `druid` | `diandian123` | 数据库连接池与 SQL 监控 |
| Swagger 文档 | http://localhost:8080/swagger-ui/index.html | — | — | 无需登录，直接访问 |
| MySQL 数据库 | localhost:3306 | `root` | `111111` | 数据库 root 账号 |

---

## 五、验证清单

| 验证项 | 操作 | 预期结果 |
|---|---|---|
| 后端启动 | IDEA 运行 RuoYiApplication | 控制台输出 `Started RuoYiApplication`，端口 8080 有响应 |
| 管理后台首页 | 浏览器访问 http://localhost:8099 | 显示登录页 |
| 管理员登录 | 输入 admin / admin123 + 验证码 | 进入系统首页，侧边栏显示"点点商城管理系统" |
| 商品列表 | 左侧菜单 → 商品管理 → 商品列表 | 显示 5 款商品（含 AI 商品图片） |
| 品牌管理 | 左侧菜单 → 商品管理 → 品牌管理 | 显示 Apple、华为、小米 3 个品牌及其 Logo |
| 商品分类 | 左侧菜单 → 商品管理 → 商品分类 | 显示手机数码/家用电器树形分类 |
| 优惠券活动 | 左侧菜单 → 营销管理 → 优惠券活动 | 显示 8 张节日主题优惠券 |
| Druid 监控 | 左侧菜单 → 系统监控 → 数据监控 | 跳出 Druid 登录页，druid/diandian123 登录后进入监控台 |
| Swagger 文档 | 访问 http://localhost:8080/swagger-ui/index.html | 显示完整 API 接口文档 |
| H5 移动端 | 浏览器访问 http://localhost:3000 | 显示商城 H5 首页 |

---

## 六、常见问题

| 问题 | 原因 | 解决方案 |
|---|---|---|
| `error:0308010C:digital envelope routines::unsupported` | Node 17+ 与 webpack 4 的 OpenSSL 不兼容 | `package.json` 已用 cross-env 永久修复，直接 `npm run dev` 即可 |
| `only_full_group_by` SQL 报错 | MySQL 8.0 默认 GROUP BY 严格模式 | `SET GLOBAL sql_mode` 移除该项 + 修改 `my.ini` 永久关闭 |
| Druid 监控台报"账号密码错误" | 后端未重启，JVM 仍使用旧配置文件 | 停掉 IDEA 中的 RuoYiApplication → 重新运行 |
| 前端 8099 页面空白 | 后端 8080 未启动或代理配置不对 | 确保后端先启动，`.env.development` 中 `VUE_APP_BASE_API` 为 `/dev-api` |
| 商品图片裂图 | `pms_product.pic` 指向了不可达 URL | 确保图片存在 `C:/ruoyi/uploadPath/product/`，字段为 `http://localhost:8080/profile/...` |
| MySQL 连接被拒 "Access denied" | 密码不对 | 确认 `application-druid.yml` 中 password 为 `111111` |
| Redis 连接失败 "Connection refused" | Redis 服务未启动 | 运行 `redis-cli ping` 确认返回 `PONG` |
| Lombok 相关编译错误 | IDEA 未安装 Lombok 插件或未开启注解处理 | Settings → Plugins → 安装 Lombok；Settings → Compiler → 勾选 Annotation Processing |
| 端口被占用 | 8080/8099 已有其他进程 | `netstat -ano \| findstr :8080` 查看占用进程并关掉，或修改 `application.yml` 的 `server.port` |
