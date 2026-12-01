# Unity Token Saver

针对 **Unity 工程 + AI Coding Agent（Codex / Claude Code / Cursor / Antigravity / OpenCode）** 的上下文与 token 优化套件。

本仓库聚焦解决 Unity 开发中最容易消耗额度的四类问题：
1. 盲扫 `Library/`、`Temp/`、`Logs/`、`Plugins/`、`.csproj` 及二进制资产。
2. 通读动辄数万行的 `.unity` / `.prefab` / `.asset` 序列化 YAML 与 `.meta`。
3. Unity MCP 滥用无限制层级树、全量 Info 日志、频繁编译轮询与无效截图。
4. 多轮长对话打穿 Prompt Cache 或被冗长终端输出撑爆上下文。

---

## 前置要求：配套下载的技能与工具

本仓库的 `unity-token-saver` Skill 专注于 **Unity 工程与 Unity MCP 层的增量约束**，不重复内置通用文件读写策略、终端日志压缩与回复压缩规则。使用前请先按你使用的客户端下载配套组件：

| 组件 | 作用 | 适用客户端 | 下载地址 |
| :--- | :--- | :--- | :--- |
| **RTK (Rust Token Killer)** | 拦截 `git diff` / `grep` / 构建与测试输出，压缩 CLI 返回 | Codex / Claude Code / Cursor 等终端代理 | [rtk-ai/rtk](https://github.com/rtk-ai/rtk) |
| **Caveman** | 去除寒暄与冗余过渡语，压缩模型输出 token | Codex / Claude Code / 通用 Skills 客户端 | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) |
| **agy-fast-io** | 先定位后分段精读、批处理读写与精简回答规则 | Antigravity | [oil-oil/agy-fast-io](https://github.com/oil-oil/agy-fast-io) |
| **agy-fast**（可选） | 批量搜索、符号大纲与原子多文件编辑 MCP 加速 | Antigravity | [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) |
| **Densely**（可选进阶） | 大体积日志/JSON 无损压缩与服务端正则检索 MCP | Claude Code / Cursor 等 MCP 客户端 | [alibaizhanov/densely](https://github.com/alibaizhanov/densely) |

### 配套组件下载与安装

#### 1. 安装 Caveman（全局精简输出技能）

```bash
npx skills add JuliusBrussee/caveman -g
```

#### 2. 安装 RTK（CLI 输出压缩代理）

```bash
curl -fsSL https://raw.githubusercontent.com/rtk-ai/rtk/master/install.sh | sh

# Claude Code 等默认初始化
rtk init

# OpenAI Codex CLI 专用初始化
rtk init -g --codex
```

#### 3. （可选）安装 Densely（大日志无损压缩 MCP）

```bash
pip install "densely[mcp]"
claude mcp add --scope user densely -- "$(which densely-mcp)"
```

> Antigravity 用户请同时从 [oil-oil/agy-fast-io](https://github.com/oil-oil/agy-fast-io) 下载接入 `fast-io` 规则插件；Codex 用户可直接复用本仓库 `templates/AGENTS.snippet.md` 中的分段读写规则，无需安装 Antigravity 专属插件。

---

## 本仓库安装步骤

### 1. 克隆并复制 Skill

```bash
git clone https://github.com/cansinoleighann-afk/Unity-Token-Saver.git
```

将 `skills/unity-token-saver/` 复制到对应客户端的技能目录：
- **Codex / Antigravity / 通用项目级**：`<UnityProject>/.agents/skills/unity-token-saver/`（或全局 `~/.agents/skills/unity-token-saver/`）
- **Claude Code**：`<UnityProject>/.claude/skills/unity-token-saver/`（或全局 `~/.claude/skills/unity-token-saver/`）

### 2. 复制忽略文件到 Unity 工程根目录

从 `templates/` 中复制对应工具的忽略文件到 `<UnityProject>/` 根目录：
- Codex：`.codexignore`
- Claude Code：`.claudeignore`
- Cursor：`.cursorignore`

### 3. 配置极简项目索引

参考 `templates/AGENTS.snippet.md`，在 `<UnityProject>/AGENTS.md`（Claude Code 为 `CLAUDE.md`）补全你的业务脚本与 Prefab 目录映射。
- 建议控制常驻指令在 **80 行以内**；
- 长任务进行期间**不要中途修改该文件或切换 MCP 工具暴露列表**，以免打穿前缀缓存（Prompt Cache）。

### 4. 收紧 Unity MCP 工具暴露

如果使用的 Unity MCP 支持精简模式（例如 `core` 与 `full` 分级暴露），日常开发请保持精简模式，并关闭当前无关的其他 MCP Server，避免大量闲置工具 Schema 占用初始上下文。

---

## 效率边界（避免省过头导致返工）

- **UI 与视觉任务保留截图验收**：纯逻辑、数值或字段修改免截图；涉及 uGUI 排版、字体、材质或物体位置表现时，**保留最终 1 次 Game View 验收截图**，避免仅凭属性数值漏掉遮挡或越界。
- **层级树限深不等于禁查**：默认限制 `2~3` 层，未命中目标时按已知父节点路径继续局部下钻。
- **功能闭合再切新会话**：不要在紧耦合功能做到一半时强行清空上下文；等当前独立功能验证闭合后再开新线程或执行 `/clear`。
