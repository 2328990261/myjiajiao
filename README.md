# 91家教（myjiajiao）

91家教是一套面向家教中介/平台的综合业务系统，包含 **PHP 后端（ThinkPHP 6）**、**管理端与用户端 Vue 前台**、**微信/支付宝 uni-app 小程序** 等模块。

| 项目 | 地址 |
|------|------|
| **GitHub** | https://github.com/2328990261/myjiajiao |

---

## 快速开始

### 克隆代码

```bash
git clone https://github.com/2328990261/myjiajiao.git
cd myjiajiao
```

> 根目录下一层为 **`tjiajiao91-main/`**，业务代码在该目录内。

### 数据库

直接使用**完整数据库备份**初始化：

1. 在 MySQL 中创建空数据库
2. 导入完整 SQL 文件（仓库内路径：`tjiajiao91-main/new_system/SQL/myjiajiao.sql`）
3. 在后端 `.env` 中配置数据库连接

```bash
mysql -u用户名 -p 数据库名 < tjiajiao91-main/new_system/SQL/myjiajiao.sql
```

也可通过管理后台 **数据导入** 功能上传 `.sql` 文件导入。

### 后端

```bash
cd tjiajiao91-main/new_system/backend
composer install
cp .env.example .env   # 配置数据库等
```

Web 根目录指向 `backend/public/`，验证：`http://localhost/api/cities`

### 前端

```bash
# 管理端
cd tjiajiao91-main/new_system/frontend/admin
npm install && npm run dev

# 用户站
cd tjiajiao91-main/new_system/frontend/user
npm install && npm run dev
```

### 小程序

- 微信：`tjiajiao91-main/微信小程序/预约家教小程序/`
- 支付宝：`tjiajiao91-main/预约家教小程序(支付宝)/`

使用 HBuilderX 或对应开发者工具打开，在 `config/env.js` 中配置后端 API 地址，在 `manifest.json` 中配置 AppID。

---

## 目录导引

| 路径 | 说明 |
|------|------|
| `tjiajiao91-main/new_system/backend/` | PHP 后端、路由、控制器、模型、`public/` 站点入口 |
| `tjiajiao91-main/new_system/frontend/admin/` | 管理端前端（Vue 3 + Element Plus） |
| `tjiajiao91-main/new_system/frontend/user/` | 用户站（Vue 3 + Vite） |
| `tjiajiao91-main/微信小程序/预约家教小程序/` | 微信 uni-app 小程序 |
| `tjiajiao91-main/预约家教小程序(支付宝)/` | 支付宝端 uni-app 小程序 |
| `tjiajiao91-main/new_system/SQL/myjiajiao.sql` | 完整数据库备份 |
| `nginx_production.conf` | 生产环境 Nginx 配置参考 |
| `thinkphp_rewrite.conf` | ThinkPHP 伪静态规则参考 |

---

## 技术栈

- **后端**：PHP 7.4+ · ThinkPHP 6 · MySQL
- **Web 前端**：Vue 3 · Vite 7 · Element Plus · Pinia
- **小程序**：uni-app · uni-ui

---

## 环境配置

### Coze 简历解析

教师端「从简历文件导入」需在后端 `.env` 中追加：

```ini
COZE_RESUME_TOKEN=你的Token
COZE_RESUME_RUN_URL=https://g4w3zctmc2.coze.site/run
```

Token 在 Coze 部署页 → 执行工作流 → Header → API Token 获取。保存后重启 PHP 服务。

接口：`POST /api/teacher-register/parse-resume`（上传 pdf/doc/docx/jpg/png，或传 `resume_url`）

---

## 生产部署

### Nginx

参考根目录 `nginx_production.conf`，要点：

- API 路由（`/admin/api/`、`/api/`）须在前端 SPA 路由之前
- 管理端静态文件：`/admin` → `public/admin`
- 用户站静态文件：`/user` → `public/user`
- ThinkPHP 入口：`public/index.php`

### 后端发布（推荐）

采用 `releases/` + `shared/` + `current` 软链接结构，避免覆盖式上传：

- `shared/.env`、`shared/runtime/`、`shared/public/uploads/` 跨版本共享
- 每次发布上传到新的 `releases/时间戳/` 目录
- 切换 `current` 软链接即可发布或回滚

站点根目录指向 `current/public`。

### 前端构建

```bash
cd tjiajiao91-main/new_system/frontend/admin && npm run build
cd tjiajiao91-main/new_system/frontend/user && npm run build
```

构建产物分别部署到 `backend/public/admin/` 与 `backend/public/user/`。

---

**开发团队**：深圳市乐学活教育科技有限公司  
**许可证**：仅供学习与内部使用
