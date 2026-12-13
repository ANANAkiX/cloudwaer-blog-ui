# Cloudwaer Blog UI

**CloudWaer 博客前台** —— 多作者内容平台的公开展示与写作端：Markdown 文章、微论坛、合集、站点配置驱动布局，深色模式与流畅阅读体验。

| | |
|---|---|
| 📝 在线演示 | **https://blog.cloudwaer.cn/** |
| 🌐 产品入口 | https://www.cloudwaer.cn/ |
| 🛠 管理后台 | https://admin.cloudwaer.cn/ |
| 后端仓库 | [ANANAkiX/cloudwaer](https://github.com/ANANAkiX/cloudwaer) |
| 管理端仓库 | [ANANAkiX/cloudwaer-ui](https://github.com/ANANAkiX/cloudwaer-ui) |

---

## 在线预览

打开 **[https://blog.cloudwaer.cn/](https://blog.cloudwaer.cn/)** 即可浏览文章与微论坛；注册登录后可评论、发帖与申请博客主。

### 界面截图

**首页（三栏布局 · 精选与文章流）**

![博客首页](docs/screenshots/blog-home.png)

**文章详情（Markdown · TOC · 代码高亮）**

![文章详情](docs/screenshots/blog-article.png)

**微论坛**

![微论坛](docs/screenshots/blog-forum.png)

更多：[`docs/screenshots/`](docs/screenshots/)（归档等）。

---

## 功能亮点

| 能力 | 说明 |
|------|------|
| 文章阅读 | Markdown、代码高亮、Mermaid、目录 TOC、阅读进度、浏览量 |
| 首页编排 | 精选卡 + 文章流 + 侧栏（分类/热门/标签云/关于），支持站点配置驱动 |
| 微论坛 | 话题短帖、两级回复、点赞 |
| 写作 | `/write` 分屏/悬浮预览、标签可搜可建、合集、MD/TXT/PDF/DOCX 导入 |
| 个人中心 | 我的文章、我的合集、账号设置 |
| 互动 | 两级评论、点赞（文章/评论/话题/回复） |
| 体验 | 暗色模式、字号/布局偏好、中英界面、路由过渡动效 |
| 认证 | 注册登录（`clientId: blog`）、GitHub OAuth |

### 角色模型

| 角色 | 能力 |
|------|------|
| 匿名 | 浏览已发布内容、搜索、归档 |
| 访客 GUEST | 评论、点赞、发话题、申请博客主 |
| 博客主 BLOGGER | 文章 / 合集 CRUD（仅本人 `author_id`） |
| 管理员 ADMIN | 全站治理（在管理端） |

---

## 技术栈

- Vue 3 · Vite 5 · TypeScript · Vue Router · Pinia
- Axios · marked · highlight.js · mermaid
- Element Plus（局部组件；整体为自定义博客主题，非后台风格）
- 设计令牌：纸白 / 墨色 / 靛蓝（见 `src/style.css`，**主题变量驱动，适配深色**）

---

## 快速开始

```bash
# Node.js 18+
npm install

# 开发 → http://localhost:4100
npm run dev

# 构建 / 预览
npm run build
npm run preview
```

### 对接后端

`.env`：

```bash
VITE_GATEWAY_ORIGIN=http://localhost:9999
```

请先启动 [cloudwaer](https://github.com/ANANAkiX/cloudwaer) 后端（单体 boot `:9999`），并导入 `cloudwaer` + `cloudwaer_blog` 等数据库。

线上站点已配置生产 API；本地开发将 `/api` 代理到 `VITE_GATEWAY_ORIGIN`。

---

## 目录结构

```text
src/
├── api/           # request.ts（Result 解码）+ blog.ts 类型化接口
├── layouts/       # BlogLayout（导航、搜索、头像菜单、页脚）
├── views/         # Home / Article / Write / Forum / Archive / About / Profile / Login…
├── components/
│   ├── home/      # 精选、列表、侧栏卡片
│   └── article/   # 作者、阅读信息、互动、TOC、相关阅读
├── config/        # 首页/文章侧栏模块编排默认值
├── stores/        # auth + settings（主题/字号/布局/语言）
└── style.css      # 设计令牌与全局 markdown 样式
```

### 主要路由

| 路径 | 页面 |
|------|------|
| `/` | 首页 |
| `/article/:id` | 文章详情 |
| `/forum` · `/forum/:id` | 微论坛 / 话题 |
| `/archive` | 按月归档 |
| `/write` | 写作（需登录 + 博客主权限） |
| `/profile` | 个人中心 |
| `/about` | 关于 |
| `/login` · `/register` | 认证 |

---

## 与平台关系

```text
cloudwaer-blog-ui  ──X-Client-Id: blog──►  cloudwaer 后端  ──►  cloudwaer_blog 库
cloudwaer-ui       ──X-Client-Id: admin─►  （治理 / 审核 / 站点设置）
```

- 两端 Token **不通用**；登录必须携带 `clientId`
- 站点标题、导航、首页/文章布局由管理端「站点设置」下发（`GET /blog/open/setting`）
- 写作与发布在本前台；管理端负责审核与治理

产品入口：[https://www.cloudwaer.cn/](https://www.cloudwaer.cn/)

---

## License

MIT（见 `package.json`）
