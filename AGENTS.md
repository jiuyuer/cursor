# AGENTS.md

## 项目概述

本仓库（`jiuyuer/cursor`）当前为占位仓库，仅包含 `test.md`（内容为 `# cursor`）。尚无应用源码、依赖清单、构建脚本或测试套件。

## Cursor Cloud specific instructions

### 服务

| 服务 | 是否必需 | 说明 |
|------|----------|------|
| 无 | — | 当前仓库没有可启动的应用、数据库或 API 服务 |

### 依赖安装

无需安装任何语言运行时或包管理器依赖。VM 启动时的 update 脚本为无操作（`true`）。

### 常用命令

当前仓库未定义 lint、test、build 或 dev 命令。若后续添加了应用代码，请在本节补充对应命令，并更新 VM update 脚本。

### 验证环境是否正常

在仓库根目录执行：

```bash
git status
cat test.md
```

预期：`git status` 显示干净工作区（或有预期中的未提交变更），`test.md` 输出 `# cursor`。

### 注意事项

- 若需要端到端开发/测试，需先向仓库添加实际应用代码及依赖配置（如 `package.json`、`requirements.txt`、`docker-compose.yml` 等）。
- 添加依赖后，请同步更新本节与 VM update 脚本。
