# rock3 文档索引

本文是 rock3 仓库群的公开文档入口。公开文档只包含工程思想、总体架构与通用规约；
本地开发设计、具体工程实现、决策记录、版本计划、实测证据与状态台账由内部文档叶维护，
不在公开面保留副本。

## 公开文档叶

公开文档住 `docs-rock/`，各文件以 front matter 的 `visibility` 标注公开可见：

| 路径 | 内容 |
|---|---|
| [`docs-rock/README.md`](docs-rock/README.md) | 公开文档叶说明与可见性纪律 |
| [`docs-rock/architecture/architecture.md`](docs-rock/architecture/architecture.md) | 总体架构概述：设计原则、分层、模块模型、HAL、IPC、跨平台部署与质量约束 |
| [`docs-rock/process/naming.md`](docs-rock/process/naming.md) | 命名规约：符号前缀矩阵、主题、能力格与模块目录结构 |

## 各仓文档入口

### 基座与契约

| 路径 | 内容 |
|---|---|
| [`../README.md`](../README.md) | 项目总览与仓库群说明 |
| [`../rock3-base/README.md`](../rock3-base/README.md) | 基座层职责与模块边界 |
| [`../rock3-base/os/README.md`](../rock3-base/os/README.md) | 操作系统双轨：发行版快路与 Buildroot 保底轨 |
| [`../rock3-base/os/buildroot/patches/README.md`](../rock3-base/os/buildroot/patches/README.md) | 内核与引导构建补丁及核对流程 |
| [`../rock3-base/os/distro/README.md`](../rock3-base/os/distro/README.md) | 发行版快路：打包、系统单元与板卡适配 |
| [`../rock3-base/ota/README.md`](../rock3-base/ota/README.md) | OTA 槽位切换与升级工具 |
| [`../rock3-base/runtime/README.md`](../rock3-base/runtime/README.md) | 基座运行时 crate 职责与依赖约束 |
| [`../rock3-base/runtime/kernel/rr-core/README.md`](../rock3-base/runtime/kernel/rr-core/README.md) | 机制核：总线语义与模块运行时状态机 |
| [`../rock3-base/runtime/kernel/rr-bus/README.md`](../rock3-base/runtime/kernel/rr-bus/README.md) | 总线常量、订阅与回压约束 |
| [`../rock3-base/runtime/protocols/rr-ipc/README.md`](../rock3-base/runtime/protocols/rr-ipc/README.md) | 协议与传输层：帧读写与契约再导出 |
| [`../rock3-base/runtime/protocols/rr-ota/README.md`](../rock3-base/runtime/protocols/rr-ota/README.md) | 升级双轨类型形状 |
| [`../rock3-base/runtime/platform/rr-hal/README.md`](../rock3-base/runtime/platform/rr-hal/README.md) | 硬件抽象层 trait 面与后端 |
| [`../rock3-base/runtime/sdk/rr-hal-api/README.md`](../rock3-base/runtime/sdk/rr-hal-api/README.md) | 能力面契约层：同步 trait 与值类型 |
| [`../rock3-base/runtime/sdk/rr3mod/README.md`](../rock3-base/runtime/sdk/rr3mod/README.md) | 模块公共骨架与启动序列编排 |
| [`../rock3-base/runtime/services/rr-registry/README.md`](../rock3-base/runtime/services/rr-registry/README.md) | 清单字段字典与主题注册表校验 |
| [`../rock3-base/runtime/services/rrd/README.md`](../rock3-base/runtime/services/rrd/README.md) | 守护进程装配层 |
| [`../rock3-contracts/README.md`](../rock3-contracts/README.md) | 字节级契约入口与演进规则 |
| [`../rock3-contracts/compat/README.md`](../rock3-contracts/compat/README.md) | 跨代兼容对拍向量 |
| [`../rock3-contracts/platform/README.md`](../rock3-contracts/platform/README.md) | 平台事实表 schema |
| [`../rock3-contracts/messaging/events/README.md`](../rock3-contracts/messaging/events/README.md) | 事件负载 schema 登记规则 |
| [`../rock3-contracts/wire/golden/README.md`](../rock3-contracts/wire/golden/README.md) | 字节基准向量 |

### 模块、装配与硬件

| 路径 | 内容 |
|---|---|
| [`../rock3-modules/README.md`](../rock3-modules/README.md) | 模块名册与目录约定 |
| [`../rock3-modules/rr3-sense/README.md`](../rock3-modules/rr3-sense/README.md) | 感知模块：音频采集与环境传感器 |
| [`../rock3-modules/rr3-act/README.md`](../rock3-modules/rr3-act/README.md) | 执行模块：舵机、灯光与反射环 |
| [`../rock3-modules/rr3-interact/README.md`](../rock3-modules/rr3-interact/README.md) | 交互模块：表情、语音播放与面板 |
| [`../rock3-modules/rr3-power/README.md`](../rock3-modules/rr3-power/README.md) | 电源模块：电池、充电与低压保护 |
| [`../rock3-modules/rr3-connect/README.md`](../rock3-modules/rr3-connect/README.md) | 连接模块：网络链路、云端会话与配网 |
| [`../rock3-modules/rr3-brain/README.md`](../rock3-modules/rr3-brain/README.md) | 认知模块：语音识别、模型推理、语音合成与对话编排 |
| [`../rock3-modules/rr3-sdk/README.md`](../rock3-modules/rr3-sdk/README.md) | 对外 SDK 门面 |
| [`../rock3-profiles/README.md`](../rock3-profiles/README.md) | 机型装配单名册与规则 |
| [`../rock3-hardware/README.md`](../rock3-hardware/README.md) | 接线真值与平台事实数据 |

### 工具与质量

| 路径 | 内容 |
|---|---|
| [`../rock3-tools/README.md`](../rock3-tools/README.md) | 主机侧工具名册 |
| [`../rock3-tools/cli/rr3-ctl/README.md`](../rock3-tools/cli/rr3-ctl/README.md) | 总线侧运维命令行工具 |
| [`../rock3-tools/cli/rr3-mkmod/README.md`](../rock3-tools/cli/rr3-mkmod/README.md) | 模块骨架生成器 |
| [`../rock3-tools/deploy/README.md`](../rock3-tools/deploy/README.md) | 固件烧录与发布制品部署 |
| [`../rock3-tools/firmware/esp32-periph-base/README.md`](../rock3-tools/firmware/esp32-periph-base/README.md) | ESP32 外设底座固件 |
| [`../rock3-tools/firmware/espidf-std-hello/README.md`](../rock3-tools/firmware/espidf-std-hello/README.md) | 固件构建链冒烟件 |
| [`../rock3-tools/firmware/espidf-sentinel/README.md`](../rock3-tools/firmware/espidf-sentinel/README.md) | 运行机制核的微控制器哨兵固件 |
| [`../rock3-tools/firmware/pi-periph-base/README.md`](../rock3-tools/firmware/pi-periph-base/README.md) | 树莓派板侧外设后端 |
| [`../rock3-tools/probes/pi-periph-probe/README.md`](../rock3-tools/probes/pi-periph-probe/README.md) | 板上取证探针工具集 |
| [`../rock3-tools/sim/rr3-sim/README.md`](../rock3-tools/sim/rr3-sim/README.md) | 无硬件全链路模拟器 |
| [`../ci/README.md`](../ci/README.md) | 质量门禁步骤与判据说明 |

## 文档纪律

- 每类事实只有一个权威落点，其余文档引用而非复述，避免多处漂移；
- 文档门禁校验非空、相对链接、导航覆盖与目录卫生；
- 公开文档不得包含本机路径、凭据、内部主机名、未发布版本号或内部工程代号；
- 公开文档与内部文档的边界由文档管理仓清单声明，公开面不跨越该边界。
