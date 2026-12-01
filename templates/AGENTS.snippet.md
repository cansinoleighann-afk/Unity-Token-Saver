# Unity Project Quick Map（保持在 80 行内，不要在长任务中途修改）

- 业务脚本目录：`Assets/Scripts/`（搜索 C# 代码只查此目录及自研模块，不扫 `Assets/Plugins/`）
- UI Prefab 目录：`Assets/Prefabs/UI/`
- 配置表 / ScriptableObject：`Assets/ScriptableObjects/`
- 常用测试命令 / 启动场景：<填写你的主场景路径或 TestRunner 命令>
- 硬性边界：禁止修改/通读 `.unity`/`.prefab`/`.asset` 原文，场景与预制体变更统一走 Unity MCP。
- 检索规则：先 `grep` 定位文件与行号，再按行号分段读取（150~200 行）；不复述已读代码，只输出结论、路径与行号。
