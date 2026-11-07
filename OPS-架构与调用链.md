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


## 4. 从 CLI 到镜像、本地运行和云端部署的调用链

### 4.1 所有命令共享的前置步骤

[`cmd/cmd_root.go` 第 16–63 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/cmd/cmd_root.go#L16-L63) 注册 `build`、`env`、`image`、`cron`、`instance`、`network`、`profile`、`pkg`、`run`、`compose`、`update`、`version`、`volume`、`deploy`。`PersistentPreRunE` 若带 `--config`，先 `unWarpConfig`，再合并全局日志 flag。

各子命令再调用 `NewMergeConfigContainer(...).Merge`。合并顺序就是参数顺序（[`cmd/flags.go` 第 17–31 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/cmd/flags.go#L17-L31)）。

`lepton.NewConfig`（[`lepton/config.go` 第 13–50 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/lepton/config.go#L13-L50)）会读 `OPS_DEFAULT_CONFIG`，否则读 `~/.opsrc`。无论 JSON 里有没有，函数末尾都把 `RunConfig.Accel=true`、`RunConfig.Memory="2G"`。这与 `RunConfig.Memory` 的注释“default is 128 MiB”（[`types/config.go` 第 348–351 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/types/config.go#L348-L351)）不一致。**事实**：注释和构造函数给了两个默认值；真正放进新配置对象的是 `"2G"`。JSON 里若写出 `RunConfig.Memory`，`json.Unmarshal` 会覆盖该字段。

### 4.2 `ops build`：只构建镜像

[`cmd/cmd_build.go` 第 31–63 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/cmd/cmd_build.go#L31-L63)：

1. `lepton.NewConfig()`，`Program = args[0]`，检查文件存在。
2. 合并 config、global、nightly、nanos-version、build-image flag。
3. `getProviderAndContext` → `provider.CloudProvider`。
4. `p.BuildImage(ctx)`。
5. 打印 `Bootable image file:<path>`。

默认 `--target-cloud` 是 `onprem`（[`cmd/flags_provider.go` 第 69 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/cmd/flags_provider.go#L69)）。onprem 的 `BuildImage` 只调用 `lepton.BuildImage`（[`provider/onprem/onprem_image.go` 第 17–28 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/provider/onprem/onprem_image.go#L17-L28)）。

`lepton.BuildImage`（[`lepton/image.go` 第 27–38 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/lepton/image.go#L27-L38)）：

1. `BuildManifest`。
2. `createImageFile` → `fs.NewMkfsCommand` → `Execute`。

`BuildManifest`（[`lepton/image.go` 第 387–458 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/lepton/image.go#L387-L458)）依次：

- 下载并解压 `common.tar.gz`（证书与 DNS 辅助库），URL 常量见 [`lepton/const.go` 第 294 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/lepton/const.go#L294)。
- `AddUserProgram`：按 ELF 头第 19 字节区分 arm（183）与 x86，把程序放进镜像并设 `program`（[`fs/manifest.go` 第 75–100 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/fs/manifest.go#L75-L100)）。
- `setManifestFromConfig`：内核路径、`resolv.conf`、主机名 `uniboot`、伪造 passwd、klib、用户文件/目录、参数、环境变量（含 `OPS_VERSION`、`NANOS_VERSION`、`NANOS_ARCH`）、静态 IP、端口环境变量 `OPS_PORT`。
- Linux 上对动态链接 ELF 调用 `LD_TRACE_LOADED_OBJECTS=1` 或 `ldd` 收集共享库（[`lepton/ldd_linux.go` 第 94–119 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/lepton/ldd_linux.go#L94-L119)）。

Nanos 路径在 flag 合并阶段就定下来。`setNanosBaseImage`（[`cmd/flags_build_image.go` 第 235–248 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/cmd/flags_build_image.go#L235-L248)）：

- `--nightly`：下载 nightly。
- `--nanos-version` 非空：本地没有则 `DownloadReleaseImages`。
- 否则 `getCurrentVersion`：若 `LocalReleaseVersion == "0.0"`（没有 `~/.ops/latest.txt`），下载 `LatestReleaseVersion`。该版本在包初始化时用 HTTP GET `.../release/latest.txt` 得到（[`lepton/const.go` 第 209–224 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/lepton/const.go#L209-L224)）。

`updateNanosToolsPaths` 把 `Kernel` 设为 `<OPS_HOME>/.ops/<version>/kernel.img`，`Boot` 设为同目录 `boot.img`，并在 `NameServers` 为空时设为 `8.8.8.8`（[`cmd/flags_nightly.go` 第 96–129 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/cmd/flags_nightly.go#L96-L129)）。内核文件不存在则 `log.Fatalf`。

mkfs 不调用外部 `mkfs` 二进制。`Execute` 用 Go 写输出文件，若设置了 boot 路径就把它拷进镜像（[`fs/mkfs.go` 第 217–236 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/fs/mkfs.go#L217-L236)）。**推断**：镜像能启动，是因为其中嵌入了 Nanos 的 boot 与 kernel，而不是因为 OPS 自己实现了可启动内核。

### 4.3 `ops run`：构建后在本地虚拟机里跑

[`cmd/cmd_run.go` 第 36–89 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/cmd/cmd_run.go#L36-L89)：

1. 同样合并配置。`--qmp` 打开 QMP。
2. 有 `Mounts` 时 `onprem.AddVirtfsShares`。
3. 除非 `--skipbuild`，调用 `lepton.BuildImage`（这里直接走 lepton，不再经 provider.BuildImage）。
4. `RunLocalInstance`。

[`cmd/run_local_instance.go` 第 14–68 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/cmd/run_local_instance.go#L14-L68)：

1. `qemu.HypervisorInstance()` 在 `PATH` 里找 QEMU。找不到就返回 “No hypervisor found on $PATH”。
2. 只有 `TapName` 非空才调用 `network.SetupNetworkInterfaces` 创建 tap/bridge。
3. `hypervisor.Start(&c.RunConfig)`。前台路径是 `cmd.Run()`，会阻塞到 QEMU 退出（[`qemu/qemu_unix.go` 第 154–191 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/qemu/qemu_unix.go#L154-L191)）。

QEMU 参数（[`qemu/qemu_unix.go` 第 492–591 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/qemu/qemu_unix.go#L492-L591)）：

- x86 使用 `-machine q35`，virtio-scsi 挂 raw/qcow 磁盘，默认 `-vga none`。
- `CPUs > 0` 才加 `-smp`。`--smp` 默认值是 1，且只有 `smp > 1` 才写入 `RunConfig.CPUs`（[`cmd/flags_run_local_instance.go` 第 94–96 行与第 294 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/cmd/flags_run_local_instance.go#L94-L96)）。因此默认命令行不加 `-smp`。
- 总是加 `-m <Memory>`。
- 还有 virtio-rng、virtio-balloon。balloon 设备存在，但本仓库没有自动根据负载调节气球的控制回路。
- 网络默认 `netDevType = "user"`。`--bridged` 才改为 `tap` 并使用 `TapName`。user 模式把 `--port` / `--udp` 变成 `hostfwd`（[`qemu/qemu_unix.go` 第 311–322 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/qemu/qemu_unix.go#L311-L322)）。
- Linux 且非嵌套虚拟化时，加速参数是 `-machine accel=kvm:tcg` 与 `-cpu host`（[`qemu/qemu_unix.go` 第 457–462 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/qemu/qemu_unix.go#L457-L462)）。`/dev/kvm` 不可读写时仍可能加上该 flag，同时打出硬件加速不可用的警告。macOS 走 HVF。

`ops instance create` 走另一条本地路径：镜像必须已经在 `~/.ops/images`，然后 `OnPrem.createInstance` 把 `Background=true` 再 `hypervisor.Start`（[`provider/onprem/onprem_instance.go` 第 34–41 行与第 172–174 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/provider/onprem/onprem_instance.go#L34-L41)）。失败时命令用 `log.Fatalf`，其实现会 `os.Exit(1)`（[`log/logger_default.go` 第 76–79 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/log/logger_default.go#L76-L79)）。这解释了本次测试里 `cmd` 包在 `TestCreateInstance` 处整个进程退出。

### 4.4 `ops deploy` 与 `ops image create`：云端

[`cmd/cmd_deploy.go` 第 36–136 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/cmd/cmd_deploy.go#L36-L136) 的顺序是：

1. 合并配置，平台取 `CloudConfig.Platform`（flag 默认仍会得到 `onprem`）。
2. `GetImages`。同名镜像则 `DeleteImage`。
3. 有包则 `BuildImageWithPackage`，否则 `BuildImage`。
4. `CreateImage`（onprem 的实现直接 `return nil`，因为镜像已经在本地）。
5. 实例名设为 `<image>-<unix 秒>`，打上 image 标签，`CreateInstance`。
6. 删掉使用同一镜像名的旧实例。

`ops image create` 在 AWS/GCP/Azure 上若没有 bucket 会直接退出（[`cmd/cmd_image.go` 第 96–124 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/cmd/cmd_image.go#L96-L124)）。它停在 `CreateImage`，不创建实例。

AWS `CreateInstance`（[`provider/aws/aws_instance.go` 第 162–277 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/provider/aws/aws_instance.go#L162-L277)）按镜像 Name 标签找 AMI，没有则返回错误。然后查找或创建 VPC、安全组和子网，`Flavor` 为空时用 `t2.micro`，最后 `RunInstances`。**事实**：安全组、子网、实例类型、EBS 都是 AWS API 的参数。OPS 没有自己的 cgroup、seccomp 或网络命名空间实现。

OCI 的 `BuildImage` 在 `lepton.BuildImage` 之后调用本机 `qemu-img convert -c -O qcow2`（[`provider/oci/oci_image.go` 第 30–76 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/provider/oci/oci_image.go#L30-L76)）。本次环境没有 `qemu-img`，对应测试因此失败。

### 4.5 包与 daemon

README 的 Hello World 是 `ops pkg load eyberg/node:v16.5.0 -p 8083 -n -a hi.js`（[`README.md` 第 130 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/README.md#L130)）。`pkg load` 从 `repo.ops.city` 取包，再走与 `run` 同类的本地构建和 QEMU 路径。本次没有执行这条命令，也没有下载 Node 包。

`daemon/daemon.go` 是另一个 `main`，向本地 onprem provider 查询实例和镜像，用 gRPC 暴露出来。源码树里只有 `.proto`，没有生成的 Go 包，所以 `go test ./daemon` 在编译期失败。README 说 daemon 需要提权（suid）以便把多个服务放到 C 类网络；单次 `ops run` / `pkg load` / `instance create` 不需要它（[`README.md` 第 179–188 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/README.md#L179-L188)）。

## 5. 主要配置字段与本次核对过的最小例子

配置是 JSON，字段名就是 Go 导出名（`json:",omitempty"` 没有改名）。结构见 [`types/config.go` 第 9–136 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/types/config.go#L9-L136)。

| JSON 字段 | 作用 | 代码位置 |
| --- | --- | --- |
| `Args` | 追加到客户机程序参数。`ops build/run` 还会把程序路径插到最前 | `BuildImageCommandFlags.MergeToConfig` |
| `Dirs` / `Files` / `MapDirs` | 把宿主机目录或文件放进镜像 | `setManifestFromConfig` |
| `Env` | 客户机环境变量 | 同上 |
| `NameServers` | 写入 `/etc/resolv.conf`。空则 flag 合并时变为 `8.8.8.8` | `flags_nightly.go` 126–129 行 |
| `BaseVolumeSz` | 传给 mkfs 的文件系统大小，支持 k/m/g | `fs/mkfs.go` `SetFileSystemSize` |
| `NanosVersion` / `NightlyBuild` | 选择内核发行版 | `flags_nanos_version.go`、`flags_nightly.go` |
| `CloudConfig.Platform` | `aws`、`gcp`、`onprem` 等 | provider 工厂 |
| `CloudConfig.Flavor` | 云机型。AWS 空值变成 `t2.micro` | `aws_instance.go` 260–262 行 |
| `CloudConfig.BucketName` | AWS/GCP/Azure 上传镜像所必需 | `cmd_image.go` 96–101 行 |
| `CloudConfig.ImageName` | 云上镜像名；本地最终路径在 `RunConfig.ImageName` | build flag 合并 |
| `RunConfig.Memory` | QEMU `-m`。构造默认 `"2G"` | `lepton/config.go` 46 行；`qemu_unix.go` 547 行 |
| `RunConfig.Accel` | 是否尝试 KVM/HVF。构造默认 true，flag 默认 true | `config.go` 45 行；flag 292 行 |
| `RunConfig.Ports` | user 网卡的 TCP hostfwd，并写入 `OPS_PORT` | qemu 与 manifest |
| `RunConfig.Bridged` + `TapName` | 改用 tap，并可创建桥 | `run_local_instance.go` |
| `Mounts` | 卷标签；本地还可变成 virtfs 或额外磁盘 | onprem 与 qemu |
| `ManifestPassthrough` | 原样进入 manifest。若含 `firewall` 会加入 firewall klib | `image.go` 361–364 行 |
| `ops_render_config=true` | 用 Go 模板语法替换 JSON 中的 `$ENV` / `${ENV}` | README 218–226 行；实现位于 config 展开函数 |

### 5.1 已被本次测试实际跑通的最小构建

`cmd.TestCmdBuild` 用 `testutils.BuildBasicProgram` 生成下面这样的 Linux Go 程序并编译成 ELF，然后执行 `BuildCommand`：

```go
package main
import "fmt"
func main() { fmt.Println("hello world") }
```

对应的用户命令是：

```sh
ops build ./hello
```

本次测试进程在 `OPS_HOME=/tmp/ops-home` 下打印了 `Bootable image file:/tmp/ops-home/.ops/images/basic...`，测试断言镜像存在后删除它。同一套下载得到的 Nanos 目录是 `/tmp/ops-home/.ops/0.1.56/`（`kernel.img` 1824944 字节，`boot.img` 49664 字节，另有 `bootx64.efi` 与 `klibs`）。`common.tar.gz` 为 129206 字节。

第一轮 `TestCreateInstance` 在找不到 QEMU 并 `os.Exit` 之前已经写出镜像。测试没来得及删除，文件仍在：

- 路径：`/tmp/ops-home/.ops/images/test-create-instancehuk7P`
- 大小：15802368 字节

**事实**：这是该测试进程留下的一个镜像文件大小，对应 testutils 的 hello world ELF 与当时下载的 Nanos 0.1.56。它不是重复实验，不能当作论文中的性能或体积基准。镜像内文件系统可能有 mkfs 对齐或默认卷尾，不能把文件大小直接说成“应用体积”。

### 5.2 与当前代码一致、但本次没有把客户机跑起来的最小运行配置

本地运行还需要 `PATH` 上的 `qemu-system-x86_64`。本环境没有该二进制，所以下面命令没有被成功执行到客户机打印为止。命令与字段和当前源码一致：

```sh
ops run -p 8080 -m 128M -c config.json ./hello
```

```json
{
  "Args": ["--example"],
  "Dirs": ["static"],
  "Env": {"APP_ENV": "dev"},
  "NameServers": ["8.8.8.8"],
  "RunConfig": { "Memory": "128M" }
}
```

`-p 8080` 只做宿主机到客户机的 TCP 转发。客户机程序是否监听 8080 由 ELF 自己决定，OPS 不注入 HTTP 服务器。`-m` 非空时覆盖构造函数里的 `"2G"`。

云上最小形态在代码里还需要平台名、bucket，以及厂商凭证。本次没有凭证，也没有调用任何会创建 VPC、AMI 或实例的 API。因此这里不给出“已验证可部署”的云命令。AWS 路径在代码中的必经步骤是：本地镜像 → 上传到 bucket → 登记 AMI → `RunInstances`。

## 6. 编译与测试

环境：**事实**。

- Linux，`go version go1.26.0 linux/amd64`。
- 工作副本即上述 SHA，`GO111MODULE=on`，`OPS_HOME=/tmp/ops-home`。
- 无 AWS/Azure/GCP/OCI 等云凭证环境变量。
- `/dev/kvm` 存在（`crw-rw---- root:103`）。`qemu-system-x86_64` 与 `qemu-img` 都不在 `PATH`。
- 未执行 `ops deploy`，未调用云创建接口。

### 6.1 通过

| 命令 | 结果 |
| --- | --- |
| `go build -o /tmp/ops-bin .` | 成功。产物约 236MB。该命令只编译根 `main`，不编译 `daemon` |
| `/tmp/ops-bin version` | 进程退出码 0。输出 `Ops version: ` 为空，`Nanos version: 0.0`。`Version` 变量需发布构建用 ldflags 注入（[`lepton/const.go` 第 19 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/lepton/const.go#L19)、[`cmd/cmd_version.go` 第 20–22 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/cmd/cmd_version.go#L20-L22)）。当时还没有 `latest.txt`，本地 Nanos 版本保持初始化时的 `0.0` |
| `go test ./fs ./lepton ./log ./network ./qemu` | 全部 `ok`（0.002–0.037s） |
| `go test`：`provider/azure`、`digitalocean`、`hetzner`、`onprem`、`upcloud`、`vsphere` | 全部 `ok`（0.033–0.118s）。这些包里的测试是本地或 mock 逻辑；本次没有云凭证 |
| `cmd` 中单独重跑：`TestCmdBuild`、`TestCreateImage`、`TestDeleteImage` | `PASS`（0.21s、0.18s、0.16s）。它们真实下载了 Nanos 发行物并写出本地镜像 |
| `cmd` 中 flag/端口/日期测试 | 除下一节点名的失败外，`TestCreateBuildImageFlags`、`TestConfigFlags*`、`TestCreateInstanceFlags*`、`TestGlobalFlags*`、`TestVersionFlags*`、`TestNightlyFlags*`、`TestPkgFlags*`、`TestProvider*`、`TestRunLocalInstanceFlags*`、`TestMergeMultipleFlags`、`TestValidateNetworkPorts`、`TestPrepareNetworkPorts`、`TestSubtractDateNotation` 均为 `PASS` |

`network` 的桥和 tap 测试带 `//go:build integration`，默认 `go test` 不编译它们。本次没有跑 integration tag，也没有创建持久网卡。

### 6.2 失败与未覆盖

| 项 | 现象 | 原因 |
| --- | --- | --- |
| `go test ./...` 总退出码 | 1 | 下面三个包失败，其余包通过或没有测试 |
| `github.com/nanovms/ops/daemon` | `setup failed` | 源码 import `protos/imageservice` 等生成包，树里只有 `.proto`。`make generate` 需要 buf 且 README 禁止把生成物提交 |
| `github.com/nanovms/ops/cmd`（整包） | 约 1.0s 后 `FAIL` | `TestCreateInstance` 已建好镜像，随后打印 `No hypervisor found on $PATH`。`exitWithError` → `log.Fatalf` → `os.Exit(1)`，测试进程被直接结束。同进程里排在它后面的 `TestRunCommand`、flag 测试都没有机会运行。这是测试编写方式造成的中断，不是那些测试本身的断言失败 |
| `TestBuildImageFlagsMergeToConfig` 的两个子测试 | 在单独的 `-run 'Flags\|...'` 里 `FAIL` | 期望 `Boot`/`Kernel`/`UefiBoot` 位于 `.../.ops/0.0/`，实际位于 `.../.ops/0.1.56/`。期望值来自进程启动时的 `LocalReleaseVersion`（无 `latest.txt` 时为 `"0.0"`，[`lepton/const.go` 第 229–235 行](https://github.com/slackman-cn/ops-src/blob/a52795e38ba33a006f0ba740fee0f18fec58fbbb/lepton/const.go#L229-L235)）。被测函数在版本为 `0.0` 时下载 `latest.txt` 指向的发行版并改用该目录。其余字段在 diff 中相同。这依赖本机 OPS_HOME 的初始状态，不能单独当成功能回归 |
| `provider/oci` `TestBuildImage` | `FAIL` 0.44s | 日志先有 `file "" is missing`，随后 `exec: "qemu-img": executable file not found in $PATH`。镜像的 Nanos 部分已经开始构建，qcow2 转换没有执行 |
| 大量 provider（aws、gcp、ibm、linode、openstack、proxmox、vultr 等） | `? [no test files]` | 这些包没有 `*_test.go`。不能把“包测试通过”理解成云 API 可用 |
| 本地客户机启动 | 未完成 | 没有 QEMU 可执行文件。`/dev/kvm` 存在与否没有被这次运行用到 |
| 云上创建 | 未做 | 无凭证，且任务要求不创建计费资源 |

**事实**：构建链（下载 Nanos 0.1.56、收集 ELF、mkfs、写出镜像）在本机成立。本地启动链停在 QEMU 探测。云部署链没有执行。

