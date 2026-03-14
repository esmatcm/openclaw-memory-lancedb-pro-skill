# openclaw-memory-lancedb-pro-skill

这是一个给 **OpenClaw** 使用的 AgentSkill，专门用于：

- 安装 `memory-lancedb-pro@beta`
- 启用 `plugins.slots.memory = "memory-lancedb-pro"`
- 套用 OpenAI-compatible 的基础配置
- 避免 `plugin not found` 的切换顺序问题
- 修复运行期缺依赖（例如 `apache-arrow`）
- 验证插件是否真的注册成功、是否真的能写入 / 检索记忆

## 仓库内容

- `openclaw-memory-lancedb-pro/`：技能源码目录
- `openclaw-memory-lancedb-pro.skill`：已打包好的技能文件
- `README.md`：英文说明
- `README_CN.md`：中文说明

## 适用场景

当你要把 `memory-lancedb-pro` 接进自己的 OpenClaw，尤其是遇到下面这些情况时：

- 已经 `npm install` 了插件，但 `plugins.slots.memory` 还是报 `plugin not found`
- 插件能被发现，但运行时报缺依赖
- 想要一套稳妥的 OpenAI 初始配置
- 想确认插件不只是“加载”，而是真的能存/查记忆

## 快速使用

导入 `.skill` 包：

```bash
openclaw skills install ./openclaw-memory-lancedb-pro.skill
```

或者直接把源码目录当作本地技能引用。

## 技能重点

这个技能把最容易踩坑的点收进去了：

1. 先安装到 OpenClaw 可发现的扩展目录
2. 再切 `plugins.slots.memory`
3. 再 validate + restart
4. 再做真实写入/检索验证

避免“先切 slot，结果配置直接炸掉”的常见错误。
