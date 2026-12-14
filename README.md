# Demo Hub｜个人网页 Demo 托管中心

> 使用 GitHub 管理网页源码，通过 Cloudflare Pages 自动部署，统一发布到 `https://demo.wangyongkang.com`。

## 1. 项目用途

本仓库用于集中存放、发布和维护由本人或 AI Agent 制作的网页 Demo。

- **源码仓库：** https://github.com/MadisonWirtanen/Demo-Hub
- **公网域名：** https://demo.wangyongkang.com
- **部署平台：** Cloudflare Pages（连接 GitHub 后自动部署）
- **生产分支：** `main`
- **网页根目录：** 仓库根目录

每个 Demo 放在 `demos/<唯一标识>/` 中，使用独立目录和独立资源。发布后访问地址为：

```text
https://demo.wangyongkang.com/demos/<唯一标识>/
```

例如：`https://demo.wangyongkang.com/demos/hello-world/`

## 2. 仓库目录规范

```text
Demo-Hub/
├── README.md                 # 本说明与 Agent 操作协议
├── index.html                # 托管中心首页
├── demos/
│   ├── index.json            # Demo 注册表（首页读取此文件）
│   ├── hello-world/
│   │   ├── index.html        # 必须：网页入口
│   │   ├── demo.json         # 必须：元数据
│   │   └── assets/           # 可选：图片、CSS、JS、字体等
│   └── another-demo/
│       ├── index.html
│       ├── demo.json
│       └── assets/
└── .gitignore
```

### 命名要求

1. 所有 Demo 必须放在 `demos/` 目录下。
2. 目录名（slug）只能使用小写英文字母、数字和连字符，例如 `ai-dashboard`。
3. slug 必须唯一；上传前先检查仓库，禁止未经授权覆盖已有 Demo。
4. 每个 Demo 必须有 `index.html` 和 `demo.json`。
5. Demo 的图片、样式、脚本等资源尽量放在该 Demo 自己的 `assets/` 目录。
6. HTML 中优先使用相对路径，例如 `./assets/css/style.css`、`./assets/images/cover.png`。
7. 不要把一个 Demo 的资源放到另一个 Demo 的目录中。

## 3. demo.json 元数据格式

每个 Demo 目录必须包含 `demo.json`，编码为 UTF-8，格式如下：

```json
{
  "id": "hello-world",
  "name": "示例网页",
  "description": "这是一个网页 Demo 的简短介绍。",
  "slug": "hello-world",
  "entry": "index.html",
  "type": "static",
  "created_at": "2026-12-14",
  "updated_at": "2026-12-14",
  "tags": ["示例", "交互"],
  "status": "published"
}
```

字段说明：

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `id` | 是 | Demo 唯一标识，建议与目录名一致 |
| `name` | 是 | 展示名称 |
| `description` | 是 | 简短说明 |
| `slug` | 是 | 必须与目录名一致 |
| `entry` | 是 | 入口文件，通常为 `index.html` |
| `type` | 是 | 项目类型，静态网页填写 `static` |
| `created_at` | 是 | 创建日期，YYYY-MM-DD |
| `updated_at` | 是 | 最近更新日期，YYYY-MM-DD |
| `tags` | 否 | 标签数组 |
| `status` | 是 | `published` 或 `draft` |

## 4. Demo 注册表 demos/index.json

托管中心首页通过 `demos/index.json` 展示 Demo 列表。每次新增、修改名称/描述或下架 Demo 时，Agent 都必须同步维护该文件。

格式示例：

```json
{
  "demos": [
    {
      "id": "hello-world",
      "name": "示例网页",
      "description": "这是一个网页 Demo 的简短介绍。",
      "slug": "hello-world",
      "tags": ["示例", "交互"],
      "status": "published",
      "created_at": "2026-12-14",
      "updated_at": "2026-12-14"
    }
  ]
}
```

只将状态为 `published` 的 Demo 展示在首页。请保留其他已有条目，不要在更新时覆盖整个注册表。

## 5. AI Agent 发布流程（必须遵循）

当用户要求将网页发布到 Demo Hub 时，按以下流程执行：

### 第一步：检查仓库

读取仓库默认分支 `main` 的目录结构和 `demos/index.json`，确认目标 slug 尚未被使用。若用户指定的 slug 已存在，先询问用户是否更新该 Demo；不得擅自覆盖。

### 第二步：整理静态网页

将网页整理为可由静态服务器直接访问的文件。至少包含：

- `index.html`
- `demo.json`
- 网页运行所需的 CSS、JS、图片、字体等资源

如果原项目使用 React、Vue、Vite 等框架，应先在本地或构建环境完成构建，只上传最终静态产物；确保入口文件位于 Demo 目录根部。需要服务端、数据库或私密环境变量的功能不能仅靠 Pages 静态托管实现，须明确告知用户。

### 第三步：上传到指定目录

目标路径：

```text
demos/<slug>/
```

保留原有目录层级和资源引用。不要修改其他 Demo，不要擅自改动根目录配置。

### 第四步：更新注册表

新增 Demo 时，在 `demos/index.json` 的 `demos` 数组中追加对应条目。更新已有 Demo 时，只更新对应条目及其元数据。

### 第五步：提交到 main

建议提交说明：

- 新增：`feat(demo): publish <slug>`
- 更新：`update(demo): <slug>`
- 下架：`chore(demo): unpublish <slug>`

如果通过 GitHub API 操作，先读取最新文件内容及 SHA，再按顺序更新；不要并发写入同一个文件。涉及多个文件时，优先使用一次 Git 提交完成，避免首页注册表与网页文件短暂不一致。

### 第六步：等待部署并验证

GitHub 的 `main` 分支发生推送后，Cloudflare Pages 应自动部署。Agent 必须检查 Cloudflare 部署结果（若有权限），并实际访问最终 URL，确认页面和静态资源可用。

**只有在部署完成且访问验证通过后，才能向用户报告发布成功。** 如果 Agent 无法查看 Cloudflare 部署状态，应明确说明“代码已推送，部署状态尚未确认”，不可声称已上线。

## 6. 公网 URL 规则

```text
首页：
https://demo.wangyongkang.com/

单个 Demo：
https://demo.wangyongkang.com/demos/<slug>/
```

注意：Demo 目录名就是 URL 中的 slug。路径区分大小写的风险应避免，统一使用小写英文和连字符。

## 7. 更新、下架与删除

### 更新

1. 先检查目标 Demo 是否存在。
2. 仅修改 `demos/<slug>/` 内相关文件。
3. 更新 `demo.json` 中的 `updated_at`。
4. 同步更新 `demos/index.json` 对应条目（如名称、描述、标签或状态发生变化）。
5. 推送后等待部署并验证原 URL。

### 下架

将该 Demo 的注册表条目状态改为 `draft`，首页将不再展示。若仍保留目录，其公网 URL 仍可能可以直接访问。

### 删除

只有用户明确要求永久删除时，才删除 `demos/<slug>/` 对应目录及注册表条目。删除前确认 slug，禁止误删其他 Demo。

## 8. Cloudflare Pages 配置

在 Cloudflare Dashboard 中创建 Pages 项目并连接本仓库：

| 配置项 | 值 |
| --- | --- |
| Git 仓库 | `MadisonWirtanen/Demo-Hub` |
| 生产分支 | `main` |
| Framework preset | `None` |
| Build command | 留空（纯静态网页） |
| Build output directory | `/`（若控制台不接受，使用 `.`） |
| Root directory | 仓库根目录 |

然后在 Pages 项目的 **Custom domains** 中添加：

`demo.wangyongkang.com`

该域名已由用户在 Cloudflare 管理。请在 Cloudflare 页面按提示完成 DNS 记录和域名验证；不要擅自覆盖现有 DNS 记录。只有 Cloudflare Pages 显示域名已激活后，才能认为域名绑定完成。

## 9. 安全与限制

- 仓库及网站按公开访问设计，不要上传密码、API Key、访问令牌、个人隐私或其他机密。
- 不要把密钥写入前端代码；浏览器中的代码和资源均可被访客查看。
- 不要上传恶意程序、未经授权的内容或超出平台限制的大文件。
- 不要把本仓库当作数据库或后端服务。
- 不要擅自更改生产分支、Pages 构建设置、域名或仓库级配置。
- 未经用户明确要求，不删除、覆盖或重命名已有 Demo。

## 10. Agent 完成后必须返回的结果

使用以下 JSON 格式向用户汇报，所有状态必须如实填写：

```json
{
  "success": true,
  "demo_name": "示例网页",
  "demo_id": "hello-world",
  "repository": "https://github.com/MadisonWirtanen/Demo-Hub",
  "directory": "demos/hello-world/",
  "commit": "<实际提交 SHA>",
  "deployment_status": "success",
  "public_url": "https://demo.wangyongkang.com/demos/hello-world/",
  "verification_status": "passed"
}
```

失败时将 `success` 设为 `false`，在结果中说明失败步骤和错误原因；不要编造 commit SHA、部署状态或公网链接。

---

**核心原则：一个仓库、一个 Pages 项目、一个自定义域名、多个相互独立的 Demo。Agent 负责按规范上传、更新注册表、部署验证，并将真实公网链接返回给用户。**
