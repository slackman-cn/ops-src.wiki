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


## 7. 隔离、资源、冷启动、网络和存储分别归谁

| 机制 | 归 OPS | 归 Nanos | 归外部平台 |
| --- | --- | --- | --- |
| 单进程、无 shell、无真实用户 | 把该模型写进 charter，并放入伪造 passwd | 内核强制只有一个用户程序。实现不在本仓库 | 不参与客户机内部模型 |
| 地址空间与系统调用隔离 | 选择随镜像携带哪些 klib | 客户机内核 | 本地还有 QEMU/KVM 或 HVF 这一层；云上是厂商虚拟机或 OpenShift 的 pod/虚拟机 |
| CPU 与内存上限 | 把 `RunConfig.Memory` 变成 QEMU `-m`；`smp>1` 变成 `-smp`；把 `Flavor` 传给云 API | 在分配到的客户机内存里运行 | KVM 执行该限制；云平台按机型调度。默认本地内存是配置里的 `2G`，不是注释里的 128MiB |
| 设备直通 | `RunConfig.GPUs` 时在 Linux 上查找 vfio-pci 并加入 QEMU 设备 | 客户机驱动 | 宿主机 vfio 与 IOMMU |
| 冷启动 | 没有请求级冷启动状态机。本地冷启动就是进程启动 QEMU 并让它加载已有镜像；云上是 `CreateInstance`/`RunInstances` | 内核初始化与唯一进程启动发生在客户机内部，源码不在此 | 云厂商的虚拟机放置、磁盘挂载、网络就绪。AWS cron 的触发间隔由 EventBridge 表达式决定 |
| 网络 | 默认生成 QEMU user/slirp 与端口转发；可选创建 tap/bridge；把 IP/DNS 写入 manifest | 客户机协议栈与网卡驱动 | user 网络的 NAT 在 QEMU；tap 在宿主机内核；云上 VPC、子网、安全组、公网 IP 在厂商 |
| 根文件系统 | manifest + 纯 Go mkfs，把文件打包进镜像 | 运行时解释该文件系统（仓库称之为 TFS；`TFSv4` 是旧编码开关） | 镜像文件放在本地磁盘，或被上传为 AMI、GCS/S3 对象、qcow2 |
| 额外卷 | `volume` 命令与 `Mounts`；本地可作为第二块 virtio 盘或 virtfs | 客户机挂载逻辑 | 云盘由对应 provider 的 `VolumeService` 调用厂商 API |
| 多服务本地网络 | daemon 文档要求提权；代码是本地 gRPC 查询 | 每个服务仍是一个客户机 | 宿主机桥接网络 |
| 弹性伸缩、按调用计费、请求队列 | 本仓库没有这些控制循环 | 没有 | 若需要，只能由外部平台提供。本仓库没有实现它们 |

**推断**：把 Nanos 放进 Firecracker、Cloud Hypervisor 或现有 FaaS 节点，冷启动会变成“微虚拟机启动时间 + 内核初始化 + 单进程启动”。OPS 今天测量到的本地路径还会多一层它自己选择的 QEMU 设备模型（q35、virtio-scsi、user 网卡）。用 OPS 默认 `ops run` 测得的时间不能直接写成 Nanos 的冷启动，也不能写成 FaaS 平台的冷启动。

## 8. 面向 Serverless 论文的切入点与可复现实验

下面都是**建议**。本节没有任何本分析测得的延迟、吞吐或内存曲线。

### 8.1 适合写进论文的问题

1. **工具链与控制面分离**。OPS 证明“unikernel 镜像”可以作为部署产物，但请求路由、并发和 scale-to-zero 仍要另做。可对照 gVisor、Firecracker-based FaaS 和普通容器，比较控制面位于哪里。
2. **隔离边界的层数**。本仓库同时依赖：Nanos 单进程地址空间、QEMU/KVM 或云虚拟机、可选的云安全组。论文应分别测量“少了哪一层会失去什么”，而不是把三层合成一个“unikernel 更安全”的句子。CHARTER 里的安全目标是项目宗旨，不是本仓库给出的攻击实验。
3. **镜像内容可审计**。manifest 明确列出程序、动态库、文件和 klib。可与容器镜像的包数据库对比“攻击面清单是否可从构建工具导出”。
4. **定时启动不是函数调用**。`ops cron` 是 AWS 调度器加 EC2 生命周期。适合作为反例：名字像定时任务，语义仍是虚拟机。
5. **网络模式会污染性能比较**。默认 user-mode hostfwd 与 `--bridged` tap 不是同一条数据路径。和容器 publish 对比时必须写明模式。

### 8.2 可复现实验步骤

固定以下版本后再测，避免把浮动的 `latest.txt` 写进论文：

1. OPS 使用本提交 `a52795e38ba33a006f0ba740fee0f18fec58fbbb`。`git rev-parse HEAD` 应完全一致。fork 与 `nanovms/ops` 在此点 identical；若上游前进，不要改用新的 `master`。
2. 用 `--nanos-version` 固定内核。本次未指定时，工具自己下载到的目录名是 `0.1.56`。该字符串来自测试当时的 `latest.txt`，**不是**本 git 提交里写死的版本。论文应显式传入版本，并保存 `kernel.img` 的校验和。
3. 记录 `qemu-system-x86_64 --version`、宿主机内核、是否使用 `/dev/kvm`、命令行里实际的 `-m`、有没有 `-smp`、网卡是 `user` 还是 `tap`。
4. 工作负载用静态链接或本仓库测试同款的极小 Go hello，以及一个会 `Listen` 的程序。两者分开报。动态链接程序的镜像会多出 `ldd` 抄进去的宿主机库，换一台机器库版本就变。
5. 每次实验前使用空的 `OPS_HOME`，或删除 `latest.txt` 与版本目录，否则路径和是否重新下载都会变。
6. 建议分开计时，且每项至少重复多次再报中位数和离群值：
   - 发行物已缓存后，`ops build` 的墙钟时间与镜像字节数。
   - 镜像已存在时，从 QEMU 进程启动到客户机第一行标准输出。这才接近“本地冷启动”，其中仍含 QEMU。
   - 从宿主机对已转发端口发出第一个 HTTP 请求到响应。这含 user-mode 网络。
   - QEMU 进程的 RSS。这是宿主机视角，不是客户机内部内存。
7. 云上实验若要做，必须单独开账户并记录区域、机型、镜像注册时间与实例进入 running 的时间。本分析没有这部分数据。AWS 默认机型 `t2.micro` 是代码里的空值回退，不应用它代表“OPS 的性能”。
8. 不要把 `ops pkg load` 的 Node 包当作微基准，除非同时固定包哈希。包在 `repo.ops.city`，不在本提交里。

### 8.3 本提交不支持的结论

- 不能从本仓库写出 Nanos 比容器快或慢的数字。
- 不能把 QEMU user 网络的延迟写成 Nanos 协议栈的延迟。
- 不能把 `virtio-balloon` 的存在写成已经实现内存超售。
- 不能把 daemon 的 gRPC 端口写成已经可用的控制面；当前树缺少生成代码，测试无法编译。
- 不能把 19 个 provider 都写成已验证可部署。本次只有本地镜像构建被测试执行过。

## 9. 结论

**事实**：`slackman-cn/ops-src` 是 `nanovms/ops` 的 fork，默认分支 `master`，与上游 `a52795e38ba33a006f0ba740fee0f18fec58fbbb` 完全一致。OPS 是用 Go 编写的 Nanos 镜像构建器和多云虚拟机 CLI。它在本机把 ELF、动态库和 Nanos 内核打进磁盘镜像，再用 QEMU 启动，或把同一镜像交给云厂商创建虚拟机。

**推断**：它对 Serverless 研究的价值在于执行环境的构建与打包边界，不在于它已经是一个 FaaS 平台。隔离的客户机语义在 Nanos，虚拟化隔离在 QEMU/KVM 或云，网络与机型的大部分策略在外部平台。

**建议**：论文实验固定本 SHA 与显式 Nanos 版本，把镜像构建、QEMU 启动、端口往返和云实例启动分成四条时间线，并写明网络模式。在具备 QEMU 与明确授权的云账户之前，只能复现本报告已经做成的那一步：本地生成可启动镜像。
