# 冰柏叶小说库（NovelProject）

一个以 **ASP.NET Core 8 Web API** 为核心的在线小说阅读后端项目：提供注册登录（Identity + JWT）、小说章节与分类管理、收藏、评论点赞、阅读历史，以及基于 **SignalR** 的实时站内公告与私信等接口。

> **项目定位**：本项目主要为后端项目，核心代码与关注点是 `NovelProject/` 下的 Web API、鉴权、EF Core 数据访问与 SignalR 实时通道；`NovelWeb/` 仅为配套的演示前端，用于验证和展示后端接口。

[功能特性](#功能特性) · [界面预览](#界面预览) · [技术栈](#技术栈) · [系统架构](#系统架构) · [目录结构](#目录结构) · [快速开始](#快速开始) · [配置说明](#配置说明) · [接口一览](#接口一览) · [SignalR 实时通道](#signalr-实时通道) · [数据库设计要点](#数据库设计要点)

## 功能特性

**账号与鉴权**

* 注册 / 登录，基于 ASP.NET Core Identity + JWT Bearer
* 密码强度校验（Identity 策略）、登录失败 5 次锁定 5 分钟
* 角色声明写入 Token，便于后续扩展后台管理权限

**小说浏览与阅读**

* 列表筛选：支持分类、关键词（书名 / 作者）、连载状态筛选；排序支持「最近更新 / 点击最多 / 收藏最多」
* 详情页：展示简介、标签、章节总数、收藏状态及上次阅读位置
* 目录：服务端分页（100 章 / 页），支持正序/倒序切换并跳转任意章节
* 阅读器：上一章 / 下一章、目录抽屉、字号与行距调节、背景主题切换

**互动与历史**

* 一级评论 + 点赞切换（游客可发表评论，未登录时记录为空用户）
* 收藏 / 取消收藏（切换式接口，返回最新收藏数）
* 阅读历史：打开章节时由服务端自动写入，按「年 月」分组展示；支持单条删除，后台服务按周期自动清理旧记录

**我的小说（作者中心）**

* 新建小说（书名、分类、封面、简介），编辑已有小说（分类 / 状态 / 封面 / 简介）
* 单章添加（章节序号、标题、正文、是否锁定）
* 封面上传（支持 `jpg / jpeg / png / gif`，≤ 2 MB）

**实时能力（SignalR）**

* 私聊：一对一发消息，未读消息在连接建立/重连时自动补发
* 站内公告：首页顶部滚动「最新一条系统广播」，公告页展示最近 100 条站内公告

## 界面预览

> 以下为配套演示前端（非项目主体）的页面截图。

| 首页 | 小说列表 |
| --- | --- |
| ![首页](docs/screenshots/home.png) | ![小说列表](docs/screenshots/novels.png) |
| **作品详情** | **阅读器** |
| ![作品详情](docs/screenshots/novel-detail.png) | ![阅读器](docs/screenshots/reader.png) |
| **我的小说（作者中心）** | **我的收藏** |
| ![我的小说](docs/screenshots/my-novels.png) | ![我的收藏](docs/screenshots/bookshelf.png) |

<p align="center">
  <img src="docs/screenshots/mobile-home.png" width="300" alt="手机端首页" />
  <br />
  手机端适配：≤ 860px 时侧边栏改为抽屉，卡片两列显示
</p>

## 技术栈

**核心是后端（ASP.NET Core 8）**；下面的 Web 前端技术栈仅用于配套演示页面。

| 层 | 技术选型 | 
| ----- | ----- | 
| 后端框架 | ASP.NET Core 8（`net8.0`） | 
| 数据访问 | Entity Framework Core 8.0.34 + SQL Server | 
| 认证授权 | ASP.NET Core Identity + JWT Bearer | 
| 实时通信 | SignalR（`/Hubs/ChatRoomHub`） | 
| 接口文档 | Swagger / Swashbuckle 6.5 | 
| 定时任务 | `IHostedService`（数据库预热、阅读记录清理） | 
| 前端框架 | Vue 3.5 + TypeScript + Vite 8 | 
| UI 组件 | Element Plus 2.14 + `@element-plus/icons-vue` | 
| 状态与路由 | Pinia + Vue Router 4 | 
| 请求层 | Axios（统一信封拆包 + Token 注入 + 401 处理） | 
| 实时客户端 | `@microsoft/signalr 11` | 

## 系统架构

```mermaid
flowchart LR
    subgraph Browser["浏览器"]
        UI["Vue 3 单页应用<br/>Vite Dev Server :5173"]
    end

    subgraph Server["ASP.NET Core 8"]
        API["Web API 控制器<br/>/api/*"]
        HUB["SignalR Hub<br/>/Hubs/ChatRoomHub"]
        SVC["后台服务<br/>启动预热 / 记录清理"]
    end

    DB[("SQL Server<br/>Novelset")]

    UI -->|"HTTP /api、/Picture<br/>（Vite 代理）"| API
    UI <-->|"WebSocket /Hubs<br/>（access_token 走 query）"| HUB
    API --> EF["EF Core 8"]
    HUB --> EF
    SVC --> EF
    EF --> DB
```

**认证流程**：登录 → 后端签发 JWT → 前端存入 `localStorage` → Axios 拦截器自动附带 `Authorization: Bearer <token>`；SignalR 握手时通过 `access_token` 查询参数携带 Token，由 `JwtBearerEvents.OnMessageReceived` 取出并校验。

## 目录结构

```text
NovelProject/
├─ NovelProject.sln
├─ .gitignore
├─ README.md
├─ docs/
│  └─ screenshots/                  # 界面预览截图
├─ .github/                         # 预留：CI 工作流
│
├─ NovelProject/                    # 后端
│  ├─ Controllers/                  # Auth / Novels / Chapters / Categories /
│  │                                # Comments / Favorites / ReadingRecords /
│  │                                # Files / Notification
│  ├─ DTO/                          # 请求与响应 DTO、ApiResponse 统一信封
│  ├─ Migrations/                   # EF Core 迁移
│  ├─ Background/                   # 数据库预热、阅读记录清理
│  ├─ Picture/                      # 运行时封面上传目录
│  ├─ ChatRoomHub.cs                # SignalR Hub
│  ├─ MyDbContext.cs                # DbContext
│  ├─ JwtService.cs                 # Token 签发
│  ├─ *Config.cs                    # 各实体的 Fluent API 配置
│  ├─ appsettings.json
│  └─ Program.cs
│
└─ NovelWeb/                        # 前端
   ├─ public/images/                # 主题图、叶子 Logo、统一封面
   ├─ src/
   │  ├─ api/                       # 按模块封装的接口方法
   │  ├─ components/                # AppLayout / NovelCard / AuthDialog / NoticeMarquee ...
   │  ├─ router/                    # 路由与登录守卫
   │  ├─ stores/                    # Pinia（登录态）
   │  ├─ types/                     # 与后端 DTO 对应的 TS 类型
   │  ├─ utils/                     # axios 封装、SignalR 客户端、格式化
   │  └─ views/                     # 首页 / 列表 / 详情 / 阅读器 / 收藏 /
   │                                # 历史 / 分类 / 公告 / 我的小说
   ├─ vite.config.ts                # 别名 + 代理
   └─ package.json
```

## 快速开始

### 环境要求

| 依赖 | 版本 | 
| ----- | ----- | 
| .NET SDK | 8.0 及以上 | 
| SQL Server | 2019 及以上（本地默认实例即可） | 
| Node.js | 18 及以上 | 

### 1. 后端

```bash
cd NovelProject/NovelProject
```

**① 配置签名密钥**（不写进代码，使用 .NET User Secrets）

```bash
dotnet user-secrets set "JWT:SecKey" "<至少 32 字符的随机串>"
```

在 PowerShell 中生成一串随机密钥：

```powershell
[Convert]::ToBase64String((1..32 | ForEach-Object { Get-Random -Maximum 256 }))
```

**② 创建数据库并执行迁移**

首次使用需要安装 EF Core 命令行工具（仅需一次）：

```bash
dotnet tool install --global dotnet-ef
dotnet ef database update
```

也可以在 Visual Studio 的程序包管理器控制台中执行 `Update-Database`。

连接串默认指向本机默认实例并使用 Windows 认证，EF Core 会自动创建 `Novelset` 数据库：

```text
Server=.;Database=Novelset;Trusted_Connection=True;TrustServerCertificate=True
```

**③ 启动服务**

```bash
dotnet run
```

接口文档：<https://localhost:7112/swagger>

> 在 Swagger 页面点击 **Authorize** 填入 Token 后，即可调试带 `[Authorize]` 的接口。

### 2. 配套演示前端（可选）

```bash
cd NovelWeb
npm install
npm run dev
```

访问：<http://localhost:5173>

前端通过 Vite 代理将 `/api`、`/Picture`、`/Hubs` 转发到 `https://localhost:7112`，因此**后端必须先启动**，否则列表页会出现 `ECONNREFUSED`。

生产构建：

```bash
npm run build     # 产物输出至 dist/
```

### 3. 演示数据

书籍与章节数据存放在本地 SQL Server，由 EF Core 迁移建表后通过接口或页面创建；仓库内仅保留若干张示例封面（位于 `NovelProject/Picture/`）。注册一个账号即可上传作品、导入 TXT 或体验收藏、评论与阅读历史。

## 配置说明

| 配置项 | 本地开发 | 生产部署 | 
| ----- | ----- | ----- | 
| `ConnectionStrings:Default` | `appsettings.json`（Windows 认证，无密码） | 环境变量 `ConnectionStrings__Default` | 
| `JWT:SecKey` | `dotnet user-secrets`（不进仓库） | 环境变量 `JWT__SecKey` | 
| `JWT:ExpireSeconds` | `appsettings.json`，默认 `86400` | 同上或环境变量 | 
| `CorsSettings:AllowOrigins` | `appsettings.json`，默认 `http://localhost:5173` | 改为实际前端站点域名 | 

配置优先级：`appsettings.json` → `appsettings.{Environment}.json` → User Secrets（仅 Development）→ 环境变量 → 命令行参数（后者覆盖前者）。

> 环境中必须存在 `JWT:SecKey`，否则 JWT 签发会失败。部署到 Linux 容器时不支持 Windows 认证，请改用 SQL 登录名并授予最小权限（`db_datareader` / `db_datawriter` / `db_ddladmin`）。

## 接口一览

所有接口统一返回信封：

```json
{ "code": 200, "message": "操作成功", "data": {} }
```

分页接口的 `data` 包含 `total`（总条数）与 `data`（当前页数组），另附页码与页大小字段；字段名在不同控制器间不完全统一（`pagesize` / `pageSize`），前端按 `.total` 与 `.data` 消费。

| 模块 | 方法与路径 | 鉴权 | 说明 | 
| ----- | ----- | ----- | ----- | 
| 认证 | `POST /api/Auth/register` | 匿名 | 注册 | 
|  | `POST /api/Auth/login` | 匿名 | 登录，返回 Token / 昵称 / 用户 ID | 
| 分类 | `GET /api/Categories` | 匿名 | 分类列表（可按启用状态、排序号筛选） | 
|  | `GET /api/Categories/{id}` | 匿名 | 分类详情 | 
|  | `POST /api/Categories` | 需要 | 新增分类 | 
|  | `DELETE /api/Categories/{id}` | 需要 | 删除分类 | 
| 小说 | `GET /api/Novels` | 匿名 | 列表：分类 / 关键词 / 完结 / 排序 / 分页 | 
|  | `GET /api/Novels/{id}` | 匿名 | 详情 | 
|  | `GET /api/Novels/mine` | 需要 | 我创建的小说（分页） | 
|  | `POST /api/Novels` | 需要 | 新建小说 | 
|  | `PUT /api/Novels/{id}` | 需要 | 编辑小说（仅作者本人） | 
|  | `DELETE /api/Novels/{id}` | 需要 | 删除小说 | 
| 章节 | `GET /api/Chapters` | 匿名 | 目录（分页，可倒序） | 
|  | `GET /api/Chapters/{id}` | 匿名 | 章节正文与上下章 | 
|  | `POST /api/Chapters` | 需要 | 新增章节 | 
|  | `DELETE /api/Chapters/{id}` | 需要 | 删除章节 | 
| 评论 | `GET /api/Comments` | 匿名 | 评论列表（按小说或章节） | 
|  | `POST /api/Comments` | 匿名 | 发表评论（未登录视为游客） | 
|  | `POST /api/Comments/{id}` | 需要 | 点赞 / 取消点赞 | 
| 收藏 | `POST /api/Favorites` | 需要 | 切换收藏，返回是否已收藏与收藏数 | 
|  | `GET /api/Favorites` | 需要 | 我的收藏（分页） | 
|  | `GET /api/Favorites/check?novelId=` | 需要 | 是否已收藏该书 | 
|  | `POST /api/Favorites/remove` | 需要 | 移出收藏 | 
| 阅读记录 | `GET /api/ReadingRecords` | 需要 | 阅读历史（分页） | 
|  | `GET /api/ReadingRecords/{novelId}/last` | 需要 | 该书上次读到的章节 | 
|  | `DELETE /api/ReadingRecords?recordId=` | 需要 | 删除单条阅读记录（仅限本人） | 
| 文件 | `POST /api/Files/upload-cover` | 需要 | 上传封面（`form-data` 字段名 `file`） | 
| 通知 | `POST /api/Notification/sitewidebroadcast` | 需要 | 推送全站系统广播 | 
|  | `POST /api/Notification/notice` | 需要 | 推送站内公告（公屏消息通道） | 

## SignalR 实时通道

服务端 Hub：`/Hubs/ChatRoomHub`

| 方向 | 事件 | 载荷 | 
| ----- | ----- | ----- | 
| 服务端 → 客户端 | `ReceiveSystemMessage` | `{ title, content, time }`（首页滚动条） | 
| 服务端 → 客户端 | `ReceivePublicMessage` | 字符串（站务公告页列表） | 
| 服务端 → 客户端 | `ReceivePrivateMessage` | `{ fromUserId, fromUserName, message, messageId }` | 
| 服务端 → 客户端 | `ReceiveUnreadMessage` | 未读消息列表（连接建立 / 重连时补发） | 
| 客户端 → 服务端 | `SendPrivateMessage(toUserId, message)` | 发送私聊 | 
| 客户端 → 服务端 | `MarkMessageAsRead(messageId)` | 标记已读（仅收件人） | 
| 服务端 → 客户端 | `SendPrivateMessageSuccess` / `SendPrivateMessageFailed` / `SendMessageError` | 发送结果与错误 | 

**握手鉴权**：默认 WebSocket 无法自定义请求头，因此前端将 Token 拼在 URL 上（`?access_token=...`），后端在 `JwtBearerEvents.OnMessageReceived` 中判断请求路径是否属于 Hub，是则从查询串提取 Token 并校验。

## 数据库设计要点

* **表名前缀统一** `T_`，通过 `IEntityTypeConfiguration` + `ApplyConfigurationsFromAssembly` 自动装配
* **软删除**：书籍、章节、评论、收藏、阅读记录均带 `IsDeleted` 字段，配合全局查询过滤器（`HasQueryFilter`）自动隐藏
* **原子自增**：点击量采用 `UPDATE T_Novels SET ClickCount = ClickCount + 1 WHERE NovelId = @id`，避免「先读后写」造成的并发丢更新
* **唯一索引**：`(UserId, NovelId)` 保证同一用户对同一本书只有一条收藏 / 阅读记录
* **时间字段**：统一使用 UTC（`DateTime.UtcNow`）
* **查询优化**：只读查询统一使用 `AsNoTracking()`，列表接口使用 DTO 投影而非直接返回实体

## 已知限制与后续计划

* [ ] 统一各控制器分页返回字段命名（目前存在 `pagesize` / `pageSize` 混用）
* [ ] 补充后台管理端界面（充分利用已写入 JWT 的角色声明，管理分类、全站广播与用户状态）
* [ ] 完善软删除记录与 `(UserId, NovelId)` 唯一索引在重加收藏/重读时的兼容处理（若尚未加过滤索引）

## 免责声明

本项目仅用于学习与技术展示，书籍、封面等内容均为演示数据，请勿用于商业用途。