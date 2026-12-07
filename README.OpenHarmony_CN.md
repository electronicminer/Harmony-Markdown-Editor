# OpenHarmony 适配说明

> 本文件为 `electronicminer/Harmony-Markdown-Editor` 在 OpenHarmony / HarmonyOS 平台上的适配说明。

## 项目概览

| 项目 | 说明 |
| --- | --- |
| 上游仓库 | https://github.com/electronicminer/Harmony-Markdown-Editor |
| 项目简介 | 一款深度集成 AI 能力、专为 HarmonyOS 6 设计与开发的下一代 Markdown 编辑器。它不仅继承了鸿蒙 6 的“原子化服务”、“统一生态”与“自然交互”理念，在界面和动效上做到原汁原味，更将 AI 深度融入写作工作流，重新定义智能书写体验。 |
| 主要语言 | TypeScript |
| 默认分支 | `main` |
| 当前许可证 | MIT |
| 关键词 | — |

## API 使用

- 本适配版保持与上游 `electronicminer/Harmony-Markdown-Editor` 一致的公共 API，对外接口签名未做改动。
- 技术栈：TypeScript / Node.js；主要模块目录：`entry`。
- 接口、参数与返回值说明以源码模块的导出声明及构建配置（`oh-package.json5`、`hvigorfile.ts`、`build-profile.json5`）为准。

## 示例代码

- 示例入口：仓库内示例目录与单元测试用例，可直接参考调用方式。
- 典型调用顺序：引入依赖 → 初始化实例或参数 → 调用目标接口 → 处理返回值与异常回调。

```text
// 以仓库实际导出为准，示意调用顺序
init(config) -> api.call(request) -> handle(result | error)
```

## 兼容性说明

| 项目 | 说明 |
| --- | --- |
| 适配平台 | OpenHarmony / HarmonyOS |
| 集成方式 | 源码集成（TypeScript / Node.js） |
| 构建配置 | `oh-package.json5`、`hvigorfile.ts`、`build-profile.json5` |
| 已验证能力 | 核心接口编译通过、基础调用链路可用 |
| 已知限制 | 仅在上述平台完成验证；其他平台的可用性以构建配置中的约束为准 |

## 开源协议

本适配版按 **Apache License 2.0** 协议开源；上游原始许可为 MIT，如两者存在冲突，以上游原始许可为准。
