# 更新日志

**dsh-knowledge-base-local** 的所有重要变更都记录在此。
版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

简体中文 | [English](CHANGELOG.md)

## [1.2.6](https://github.com/CodfishYao/dsh-knowledge-base-local/releases/tag/1.2.6) - 2026-10-26

### 修复
- 面板拖拽区改为在 capture 阶段接管文件拖拽（元素上的原生监听、`dropEffect = 'copy'`、阻止冒泡），外壳的 document 级处理器不再能改写投放效果或抢走文件。

### 文档
- 桌面端对整个窗口拒收外部文件拖放：光标保持"禁止"且 `drop` 事件不会到达页面，因此即便插件已在 capture 阶段接管，拖拽上传仍无法工作。已写入「已知限制」，并给出三条替代路径：**「浏览…」**按钮、`<root>/inbox/` 目录、以及 `node kb.mjs import <目录>`。

### 变更
- 面板底部构建标记显示为 `dsh-knowledge-base-local · v1.2.6 · 2026-10-26`。

## [1.2.5](https://github.com/CodfishYao/dsh-knowledge-base-local/releases/tag/1.2.5) - 2026-10-18

### 修复
- 修复了一些设置界面中的视觉提示。
  
## [1.2.4](https://github.com/CodfishYao/dsh-knowledge-base-local/releases/tag/1.2.4) - 2026-10-18

### 变更
- 新增 Node.js 构建脚本（`scripts/build.js`），将所有分发文件复制到 `lib/`。
- 更新 package.json 的 `exports`、`bin`、`files` 字段，指向 `lib/` 输出。
- `.gitignore` 增加 `lib/` 排除规则（生成产物）。

## [1.2.3](https://github.com/CodfishYao/dsh-knowledge-base-local/releases/tag/1.2.3) - 2026-10-18

### 修复
- PDF 解析器正确提取 ObjStm 压缩对象中的内容（PDF 1.5+，索引偏移与空白处理修正）。
- Embedding API 调用添加指数退避重试（最多 3 次，支持 `Retry-After` 响应头），处理 HTTP 429/5xx。

### 变更
- `embedding.batchSize` 默认值从 32 调整为 10，兼容 DashScope API 网关限制（上限 20）。

## [1.2.2] - 2026-10-18

### 修复
- DashScope 原生 embedding API：请求格式改为 `input.texts`（非 `input.contents`），端点路径改为 `/api/v1/services/embeddings/text-embedding/text-embedding`。
- Embedding 格式检测逻辑改进：端点在 `/api/v1` 下或模型名包含 `text-embedding` 时按 DashScope 处理；OpenAI 兼容端点保留 `{"input": [...]}` 格式。
- `bin` 字段重写为 npm 接受格式（`kb.mjs`），防止发布时被自动移除。

## [1.2.1] - 2026-10-18

### 修复
- DashScope embedding 首次实现（请求/响应格式）。由 1.2.2 取代，修正字段名和端点路径。

## [1.2.0] - 2026-10-17

### 新增
- 批量删除（`bulkRemove`）、清空回收站（`emptyTrash`）、一键清空（`wipe`）操作，按权限分级控制：批量操作需 delete 权限 + 集合范围 + 所属关系；一键清空需 security（owner）角色 + 输入确认词 `WIPE`。库锁定态全部拒绝。
- 面板"文档"页新增危险操作区，对应 `kb_manage` action、`/kb-api` 路由、`kb.mjs` 命令。
- `dsh-kb` CLI 二进制文件和 `prepublishOnly` 测试钩子。
- 中英双语文档（`README.md` / `README.zh.md`）、`SECURITY.md` / `SECURITY.zh.md`、`CONTRIBUTING.md` / `CONTRIBUTING.zh.md`、本更新日志、`LICENSE`、`.gitignore`。

### 变更
- 包名改为 `dsh-knowledge-base-local`（原私有 `@local/dsh-knowledge-base`）；插件 id、loader id、i18n 命名空间同步更新。
- 面板 UI 重写为扁平主题令牌驱动表单（分段控件、发丝分隔行、层级表面），遵循壳调色板；无字面颜色。
- 语言跟踪改为跟随壳当前 locale（`LocaleSnapshot.active`）而非浏览器语言；切换语言时面板重新渲染。
- 文档和示例不再引用私有绝对路径；配置路径以可移植的 `~/.dsh/...` 表述。

## [1.1.0] - 2026-10-17

### 新增
- PDF / Office 正文抽取（`.pdf`、`.docx`、`.xlsx`、`.pptx`），零依赖；保留原始附件并记录抽取状态。
- 面向外部客户端的 MCP 服务（stdio 和 Streamable HTTP）；工具与 Agent 侧实现一致，按令牌驱动 RBAC。
- 静态加密（逐篇 AES-256-GCM；scrypt 包裹数据密钥）和基于角色的多用户访问（`owner/admin/editor/reader`），含集合授权和 API 令牌。两项功能默认关闭。
- 面板的浏览器上传和目录导入路由。

## [1.0.0]

### 新增
- Markdown 为源的本地库、六件 Agent 工具、独立 CLI、Web 设置面板、BM25 + 向量混合检索、三档向量模式、集合、标签、回收站、版本、inbox 监听和 URL 导入。
