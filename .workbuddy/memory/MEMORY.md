# 项目长期记忆

## 项目结构
- `serve/RuoYi-Mall`：Java Spring Boot 服务端（若依商城扩展版 3.7.0）
- `serve-vue`：管理后台前端（Vue）
- `h5-app`：H5/移动端应用（Vue + uniapp）

## 服务端技术栈
- Spring Boot 2.2.13 + MyBatis-Plus 3.4.0 + Druid 连接池 + Redis + JWT
- JDK 1.8~11（禁用 JDK 17+，MyBatis 不兼容）
- Maven 多模块，启动类 `com.ruoyi.RuoYiApplication`，端口 8080
- 包名：`com.ruoyi`（框架）+ `com.cyl`（商城业务）

## 部署关键配置
- MySQL 8.x，库名 `ry`，SQL 脚本在 `sql/` 目录
- Redis 端口 6379
- `application-druid.yml` 是核心配置文件（数据源 + Redis）
- `logback.xml` 日志路径在 Windows 需改为 `C:/ruoyi/logs/mall`
- 文件上传目录 `C:/ruoyi/uploadPath` 需手动创建

## 默认登录账号
- 管理后台（serve-vue）：`admin` / `admin123`（BCrypt 已验证，status=0 正常）
- 另有 `cyl` 账号，同密码
- sys_config：验证码开启(captchaOnOff=true)、注册关闭(registerUser=false)

## 前端项目路径
- 管理后台：`serve-vue/ruoyi-mall-vue`（Vue2 + vue-cli 4 + element-ui，端口 8099）
- 移动端：`h5-app/ruoyi-mall-uniapp`（uniapp + Vue3 + vite，端口 3000）
- 前端连本地后端：serve-vue 用 `/dev-api` 代理；h5-app 直连 `http://localhost:8080`
- vue-cli 4 + node 17+ 需 `NODE_OPTIONS=--openssl-legacy-provider`（已用 cross-env 永久写入 package.json，直接 `npm run dev` 即可，无需手动设环境变量）

## MySQL 配置
- 版本 8.0.46，root 密码 `111111`
- 配置文件：`C:\ProgramData\MySQL\MySQL Server 8.0\my.ini`
- 已移除 sql_mode 中的 ONLY_FULL_GROUP_BY（项目 SQL 不兼容）
- my.ini 第117行 sql-mode 永久修改
