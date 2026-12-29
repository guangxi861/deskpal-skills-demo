# DeskPal 在线技能库 · 示例索引仓库

这个目录就是「拿 GitHub 仓库当索引」的最小可用结构。直接把它推到任意一个**公开 GitHub 仓库**即可零成本使用。

## 目录结构

```text
skills-repo/
├─ index.json                  # 索引：列出技能；可直接内联声明，也可用 file 引用
└─ skills/
   └─ tender-brief.json        # 独立的技能声明文件（可选）
```

## 三步用起来

1. 新建一个公开 GitHub 仓库，把本目录里的 `index.json` 和 `skills/` 原样上传。
2. 在 DeskPal v2 打开「技能广场 → 在线技能库」，填入索引地址：

   ```text
   https://raw.githubusercontent.com/<你的账号>/<仓库>/main/index.json
   ```

   国内访问 raw 慢时可改用免费镜像（内容相同）：

   ```text
   https://cdn.jsdelivr.net/gh/<你的账号>/<仓库>@main/index.json
   ```

3. 点「拉取列表」→ 核对技能信息 → 安装，安装后可直接在对话页的技能下拉里选用。

## 索引格式（schemaVersion: 1）

索引顶层只允许这四个字段：

| 字段 | 说明 |
|---|---|
| `schemaVersion` | 固定为 `1` |
| `name` | 仓库显示名（可选，≤60 字） |
| `description` | 说明（可选，≤200 字） |
| `skills` | 技能条目数组，1–100 项 |

技能条目有两种写法：

- **内联**：条目本身就是完整技能声明（见 `weekly-brief`、`kb-policy-brief`）。
- **文件引用**：条目只写 `{ "id": "...", "file": "skills/xxx.json" }`，**不要带 name/version 等其他字段**；技能文件与索引必须**同源**、相对路径、`.json` 结尾、不含 `..`，且文件内 `id` 必须与条目一致（见 `tender-brief`）。

## 技能声明字段

| 字段 | 必填 | 约束 |
|---|---|---|
| `id` | 是 | 3–32 位小写字母/数字/连字符，字母开头；安装后本地 id 为 `sk_<id>` |
| `name` | 是 | 1–40 字 |
| `category` | 是 | 资讯 / 文档 / 写作 / 数据 / 知识库 / 学习 / 生活 / 编程 |
| `tagline` | 是 | 1–100 字 |
| `version` | 是 | `x.y.z`，用于判断是否有更新 |
| `agentId` | 是 | 必须绑定当前**已启用的子 Agent**（`sa-01` 或 `sa-02`，不能是 `main`） |
| `outputForm` | 是 | `chat` 或 `md` |
| `riskCeiling` | 是 | `L0` 或 `L1`（在线技能不允许声明 `L2`） |
| `needsKb` | 否 | 布尔值；为 `true` 时模板可使用 `{{kb}}` |
| `params` | 否 | 最多 8 个参数；`key` 小写字母开头，`type` 为 text / textarea / date / number / select。**建议写成 `required: false`**：首期对话页没有单独的技能参数表单，用户输入会通过 `{{user}}` 传入模板；设成必填而用户文本里又没给值时，计划校验会判缺参。 |
| `promptTemplate` | 是 | 10–4000 字；占位符只允许 `{{user}}`、`{{kb}}`（仅 needsKb）与已声明的参数 |

## 安全边界

- **不下载、不执行任何脚本**：只有 JSON 文本声明，没有命令、依赖或可执行字段。
- 未知字段一律拒绝，防止夹带 `script`、`command`、`tools` 等诱导性内容。
- 工具权限仍由子 Agent 的白名单决定（首期 8 个已实现工具），技能无法自行声明工具。
- 安装时服务端会重新拉取并重新校验，不信任界面传来的内容。
- 安装来源（索引地址、版本、内容哈希）记录在本地，可随时卸载；内置技能不能卸载。

## 想发新版本怎么办

把 `version` 从 `1.0.0` 改成 `1.1.0` 并推送，DeskPal 里重新「拉取列表」会显示「可更新」，点更新即可覆盖本地声明。
