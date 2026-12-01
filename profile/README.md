# 符衡 Fuheng

**以符验真，以衡定度。** An open core. Capabilities by contract.

符衡是面向 AI 的基础设施控制面。业务用户通过 AI 搭建和维护业务系统；数据库、存储、网络、模型等能力由各自的提供者按契约接入，控制面负责统一调度、审计和计量。

- **符**：能力提供者凭契约接入，准入时校验凭证，不合者不得入。
- **衡**：接入后按配额、权重与费率度量和分配。

## 仓库

| 仓库 | 内容 | 状态 |
|---|---|---|
| [fuheng-contract](https://github.com/fuhengio/fuheng-contract) | 契约规范：对象模型、能力目录、生命周期接口、数据分级路由、合规断言，以及[架构概览](https://github.com/fuhengio/fuheng-contract/blob/main/docs/architecture.md) | v0 初稿 |
| [fuheng-core](https://github.com/fuhengio/fuheng-core) | 内核、节点代理、命令行、基础控制台和参考能力包 | M0 技术摸底完成，M1 开发中 |

## 项目现状

契约规范的初稿已经公开；内核完成了技术摸底（结论见 [fuheng-core/spikes](https://github.com/fuhengio/fuheng-core/blob/main/spikes/README.md)），正在开发第一个可用版本。文中的性能数字都是目标值，所列开源组件都是候选。

## 参与

- 想了解整体设计：从[架构概览](https://github.com/fuhengio/fuheng-contract/blob/main/docs/architecture.md)开始。
- 想参与契约规范：阅读 [CONTRIBUTING.md](https://github.com/fuhengio/fuheng-contract/blob/main/CONTRIBUTING.md)。
- 安全问题请按 [SECURITY.md](https://github.com/fuhengio/fuheng-contract/blob/main/SECURITY.md) 私下报告。

## 许可与商标

开源部分采用 [Apache License 2.0](https://github.com/fuhengio/fuheng-contract/blob/main/LICENSE)。「符衡」与「Fuheng」名称的使用规则见 [TRADEMARK.md](https://github.com/fuhengio/fuheng-contract/blob/main/TRADEMARK.md)。
