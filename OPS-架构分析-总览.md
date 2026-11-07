# OPS 架构与 Serverless 适用性分析

分析对象：<https://github.com/slackman-cn/ops-src>  
固定提交：`a52795e38ba33a006f0ba740fee0f18fec58fbbb`  
默认分支：`master`  
提交说明：`sep. arch for net render str (#1800)`  
提交者时间：2026-09-29T00:03:29Z（作者 Ian Eyberg，提交者 GitHub）  
许可证：MIT（Copyright (c) 2018 NanoVMs）  
分析方式：只读源码、`git archive` 打包、本机编译与 `go test`。未改主仓库源码，未向主仓库推送，未创建 PR，未新建 fork，未创建任何云厂商计费资源。

文中用三类标签区分陈述：

- **事实**：当前提交的源码、文档、GitHub API 或本次命令输出可以直接核对。
- **推断**：由代码结构推出、但本仓库没有直接写成结论的判断。
- **建议**：面向后续论文实验的做法，不含实测性能数字。

行号链接都指向上述完整 SHA。仓库与上游 `nanovms/ops` 在该 SHA 上内容相同（见第 1 节），因此同一路径也可换成 `nanovms/ops`。


## 1. 仓库身份与上游关系

| 项 | 值 |
| --- | --- |
| 分析仓库 | `slackman-cn/ops-src`，公开 |
| 是否 fork | 是。GitHub API `parent.full_name = nanovms/ops` |
| fork 创建时间 | 2026-11-07T23:11:46Z |
| 默认分支 | `master`。`git ls-remote --symref` 与 API `default_branch` 一致 |
| HEAD | `a52795e38ba33a006f0ba740fee0f18fec58fbbb` |
| 与上游比较 | `compare/nanovms:master...slackman-cn:master` 返回 `status=identical`，`ahead_by=0`，`behind_by=0`，merge-base 即该 SHA |
| 上游同一提交 | <https://github.com/nanovms/ops/commit/a52795e38ba33a006f0ba740fee0f18fec58fbbb> |
| 规模 | 277 个 `.go` 文件，约 46023 行；`go.mod` 声明 `go 1.26.0` |

**事实**：这次读到的 fork 没有相对上游 `master` 的独有提交。对架构的结论同时适用于该 SHA 的上游 `nanovms/ops`。

## 2. 项目用途，以及 OPS、Nanos、Serverless/FaaS 的边界

### 2.1 OPS 做什么

**事实**：README 把 OPS 定义成创建并运行 [Nanos](https://github.com/nanovms/nanos) unikernel 的工具，用来把应用打包、做成镜像并作为 unikernel 实例运行。入口只有一行：

- [`ops.go` 第 7–9 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/ops.go#L7-L9)：`main` 调用 `cmd.GetRootCommand().Execute()`。
- [`CHARTER.md`](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/CHARTER.md#L13-L18) 写明 OPS 是 Nanos 的 builder/orchestrator。底层内核没有用户概念，每个虚拟机只跑一个进程。
- [`UNIKERNELS.md`](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/UNIKERNELS.md#L1-L30) 把 unikernel 描述成只跑一个应用的单进程系统；可以有多个线程；没有 shell、没有用户。文中同时说明 OPS 放入的 `/etc/passwd` 只是为了满足 libc，对应实现见 [`lepton/image.go` 第 106–113 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/lepton/image.go#L106-L113)（内容为 `root:x:0:0:root:/root:/bin/nobash`）。

本仓库不包含 Nanos 内核源码。内核、boot 镜像和 klibs 在构建时从 `https://storage.googleapis.com/nanos/release/` 下载，见 [`lepton/const.go` 第 21–38 行与第 209–224 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/lepton/const.go#L21-L38)。公共运行时包的默认仓库是 `https://repo.ops.city`。

### 2.2 三者边界

| 层次 | 在本仓库中的位置 | 实际承担的职责 |
| --- | --- | --- |
| OPS | 本仓库全部 Go 代码 | CLI、配置合并、把 ELF/包/文件收成 manifest、调用本仓库内的 mkfs 生成磁盘镜像、拼 QEMU 命令行、调用云 API 登记镜像并创建虚拟机 |
| Nanos | 不在本仓库。构建期下载的 `kernel.img`、`boot.img`、`klibs`、UEFI `.efi` | 客户机内核：单进程地址空间、系统调用、客户机网络栈、TFS 上的根文件系统语义。隔离语义由内核实现，OPS 只把程序和 klib 放进镜像 |
| 外部虚拟化与云平台 | `qemu` 包只生成命令；`provider/*` 调用厂商 SDK | 本地隔离是 QEMU/KVM（或 macOS HVF）。云上隔离、安全组、VPC、机型、磁盘是 AWS/GCP/Azure 等平台。OPS 是这些 API 的客户端 |

**事实**：仓库里没有函数调用协议、请求路由器、按请求并发上限、scale-to-zero 控制器或通用冷启动调度器。最接近“定时触发”的是 AWS 专用的 `ops cron`，它创建 EventBridge Scheduler，目标是 `ec2:runInstances`，并设置 `InstanceInitiatedShutdownBehavior=terminate`（[`provider/aws/aws_cron.go` 第 31–34 行与第 123–140 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/provider/aws/aws_cron.go#L123-L140)）。这仍是“按日程启动一台会在关机时销毁的 EC2”，调度器和虚拟机都属于 AWS。

**推断**：若论文把 Serverless/FaaS 定义为“请求或事件到来才分配执行环境、平台负责伸缩与计费粒度到调用”，OPS 本身不构成 FaaS 控制面。它提供的是 unikernel 镜像构建器和多云虚拟机编排 CLI。Nanos 提供的是比通用 Linux 更小的客户机内核，适合当作 FaaS 执行环境的候选隔离单元，但那一步需要仓库之外的平台。

**建议**：论文中把 OPS 写成“构建与部署工具链”，把 Nanos 写成“客户机内核”，把 QEMU/KVM 或云虚拟机写成“隔离与资源执行层”。不要把 README 里的 “No complex orchestration like K8S” 写成已经实现了 Serverless 控制面。

## 3. 语言、依赖与目录职责

**事实**：语言是 Go。`go.mod` 第一行模块路径为 `github.com/nanovms/ops`，Go 版本 `1.26.0`。README 写“需要 GO 1.25.x 或更高”（[`README.md` 第 75 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/README.md#L75)）。CLI 框架是 `github.com/spf13/cobra`。云 SDK 在 `go.mod` 的 require 中直接出现：AWS、Azure、GCP storage、DigitalOcean、Hetzner、Linode、OCI、UpCloud、Scaleway、Vultr、OpenStack（gophercloud）、VMware govmomi、Kubernetes client-go、Docker client 等。

| 路径 | Go 文件数（本次统计） | 职责 |
| --- | --- | --- |
| `ops.go` | 1 | 进程入口 |
| `cmd/` | 58 | Cobra 命令、flag 与配置合并。构建、运行、部署、包、实例、卷、网络、compose、cron |
| `types/` | 2 | JSON 配置结构 `Config`、`ProviderConfig`、`RunConfig` |
| `lepton/` | 26 | 默认配置、manifest 组装、镜像生成、Nanos 发行包下载、共享库收集、包仓库客户端 |
| `fs/` | 7 | manifest 数据结构与纯 Go 的 mkfs（把 boot、内核和文件写入镜像） |
| `qemu/` | 16 | 探测 `PATH` 上的 QEMU，生成并启动命令行 |
| `network/` | 7 | 本地 tap/bridge 的 iproute 封装。集成测试带 `//go:build integration` |
| `provider/` | 见下表 | `Provider` 接口的各平台实现 |
| `daemon/` | 1 | 独立 `main`。本地 gRPC（:8080）和 grpc-gateway（:8090）。依赖未入库的生成代码 |
| `protos/` | 仅 `.proto` | image/instance/volume 的 gRPC 定义。`make generate` 用 buf，README 写明生成物不要提交 |
| `crossbuild/`、`wsl/`、`hack/`、`testutils/` | 少量 | 交叉构建辅助、WSL、开发脚本、测试用的临时 Go 程序 |

`provider.CloudProvider` 的 switch（[`provider/provider.go` 第 31–93 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/provider/provider.go#L31-L93)）注册 19 个名字：`aws`、`azure`、`do`、`gcp`、`hetzner`、`hyper-v`、`ibm`、`linode`、`oci`、`onprem`、`openshift`、`openstack`、`proxmox`、`relayered`、`scaleway`、`upcloud`、`vbox`、`vsphere`、`vultr`。未知名字返回 `error:Unknown provider`。

统一接口在 [`lepton/provider.go` 第 21–46 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/lepton/provider.go#L21-L46)：`BuildImage`、`CreateImage`、`CreateInstance`、停止/启动/重启/日志，以及卷的创建、挂载、卸载。OpenShift 的类型注释写明它访问 OpenShift/Kubernetes API（[`provider/openshift/provider.go` 第 17–18 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/provider/openshift/provider.go#L17-L18)）。Relayered 从环境变量 `RELAYERED_TOKEN` 初始化（[`provider/relayered/relayered.go` 第 27–31 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/provider/relayered/relayered.go#L27-L31)）。

文本结构：

```
ops.go
  └─ cmd.GetRootCommand            Cobra
       ├─ build / image create     只产生镜像
       ├─ run                      产生镜像后本地 QEMU
       ├─ instance create          假定镜像已存在，再 CreateInstance
       ├─ deploy                   BuildImage + CreateImage + CreateInstance
       ├─ pkg load                 外部包 + 本地运行
       └─ cron                     仅 AWS EventBridge -> EC2
            │
            ▼
       provider.CloudProvider(name) ──► onprem | aws | gcp | ...
            │
            ├─ lepton.BuildImage
            │     BuildManifest  （ELF、ldd 库、文件、klib、DNS）
            │     fs.MkfsCommand.Execute  （纯 Go 写镜像；boot/kernel 来自已下载的 Nanos）
            │
            ├─ 本地：qemu.HypervisorInstance().Start
            │     默认 -netdev user + hostfwd；--bridged 才用 tap
            └─ 云：上传/登记镜像，再调用厂商 RunInstances / 等价 API
```

