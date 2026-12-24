<div align="center">

# redis-docker-build

**在 Docker 模拟的 CentOS 7.6.1810 环境中构建 Redis 二进制，用于生产环境升级**

同时产出 **x86_64**（CentOS 7.6 / 7.9）与 **aarch64**（银河麒麟 V10 SP3 / 鲲鹏 920 等）两套产物

[![GitHub Actions](https://img.shields.io/github/actions/workflow/status/JackCh3n/redis-docker-build/build.yml?label=build&logo=github)](https://github.com/JackCh3n/redis-docker-build/actions/workflows/build.yml)
[![Release](https://img.shields.io/github/v/release/JackCh3n/redis-docker-build?label=release&sort=semver)](https://github.com/JackCh3n/redis-docker-build/releases)
[![License](https://img.shields.io/github/license/JackCh3n/redis-docker-build)](LICENSE)
[![CentOS](https://img.shields.io/badge/CentOS-7.6.1810-blue)](https://hub.docker.com/_/centos)
[![Kylin](https://img.shields.io/badge/%E9%93%B6%E6%B2%B3%E9%BA%92%E9%BA%9F-V10%20SP3-red)](https://www.kylinos.cn/)

**语言 / Language：[中文](#中文) | [English](#english)**

</div>

---

# 中文

## 分支说明（重要）

本项目按 Redis 主版本拆成**两条独立维护的分支线**，因为两者的构建体系差异较大：

| 分支 | Redis 线 | 默认版本 | 许可 | 滚动 Release |
|---|---|---|---|---|
| **`main`**（当前分支） | 8.x 线 | 8.12.2 | RSALv2 / SSPLv1 / AGPLv3 | `latest` |
| **`7.x`** | 7.x 线 | 7.2.17 | BSD-3-Clause | `latest-7.x` |

- 两条线的**稳定版 tag 命名一致**：`vRedis-x.y.z`（例如 `vRedis-8.12.2`、`vRedis-7.2.17`）。
- 每个分支的 CI 只监听自己的分支（`main` 分支听 `main`/`master`，`7.x` 分支听 `7.x`），互不触发。
- 为什么拆分支：Redis 8.10 起官方重写了顶层 Makefile，`make` 会连带编译随包的 bundled modules（需要
  LLVM 21 + Rust 1.94 + CMake 3.25~3.31.6），与 7.x 线「裸跑 make 只编核心」的路径差别很大；
  拆开后 **8.x 线固定只编核心**（`make build redis`），7.x 线保持极小变动、更稳。

## 项目简介

生产环境常常需要**脱离发行版自带仓库的 Redis 版本**——CentOS 7 官方仓库的 Redis 停留在 3.x，而信创环境（银河麒麟 V10 SP3 / 鲲鹏 920）往往要求**可控来源、可复现、可审计**的二进制。本项目在 Docker 容器中**复刻生产工具链**，按需构建可直接替换的生产 Redis 二进制。

与 nginx 不同，**Redis 的动态依赖更少，但对编译器要求更高**：

| 项目 | 说明 |
|---|---|
| **CentOS 7 原装 GCC 4.8.5 无法编译 Redis ≥ 6.0** | Redis 6.0 起使用 C11 原子操作（`<stdatomic.h>`），要求 GCC ≥ 4.9（官方建议 ≥ 5.3） |
| 解决方式 | 镜像内安装 **devtoolset-10（GCC 10.2）**，产物仍只依赖 **glibc 2.17** |
| ARM64 大页陷阱 | jemalloc 将构建机页大小写死；64KB 页机器会报 `unsupported system page size`。本项目在 aarch64 上以 `--with-lg-page=16` 构建，**同时兼容 4KB / 64KB 页** |

## 支持矩阵

### 构建环境与产物运行范围

| 目标架构 | 基础镜像 | 工具链 | 产物 glibc 要求 | 可运行于 |
|---|---|---|---|---|
| **x86_64** | `centos:7.6.1810` | devtoolset-10 (GCC 10.2) | ≥ 2.17 | CentOS 7.6 / 7.9 及更高版本 |
| **aarch64** | `arm64v8/centos:7` | devtoolset-10 (GCC 10.2) | ≥ 2.17 | **银河麒麟 V10（SP1/SP2/SP3）**、统信 UOS、openEuler、CentOS/Rocky/Alma 8+、Ubuntu 20.04+、Debian 10+ 等 |

> ✅ **已针对银河麒麟高级服务器操作系统 V10 SP3 2303（aarch64 / Kunpeng-920）做适配**
> 该系统实测环境：内核 `4.19.90` / glibc `2.28-88` / GCC `7.3.0`。
> 本项目产物的 glibc 下限为 **2.17**，低于麒麟的 2.28，因此可直接运行（glibc 向后兼容）。
> 若需与本机 glibc / OpenSSL / systemd **完全一致**的产物（尤其是 TLS 场景），请使用
> [`build-native.sh`](#方式三目标机原生编译麒麟--信创推荐) 在麒麟机器上原生编译。

### Redis 版本支持

| Redis 版本 | 许可协议 | x86_64 (CentOS 7.6) | aarch64 (麒麟 V10 SP3) | 说明 |
|---|---|---|---|---|
| **8.12.2** | **RSALv2 / SSPLv1 / AGPLv3** | **✅ 默认** | **✅ 默认** | **当前最新版**（2026-12-08 安全版本）；仅核心，见下方说明 |
| 8.10.5 / 8.8.6 / 8.6.10 / 8.4.10 / 8.2.13 | 三许可 | ✅ | ✅ | 8.12 之前的 8.x 线；仅核心（均为 2026-12-08 安全版本） |
| 8.0.6 | RSALv2 / SSPLv1 / AGPLv3 | ✅ | ✅ | 仅核心（core-only） |
| 7.4.12 | RSALv2 / SSPLv1 | ✅ | ✅ | 协议变更为源码可用许可（2026-10-26 安全版本） |
| **7.2.17** | **BSD-3-Clause** | ✅ | ✅ | **最后一个 BSD 协议版本**；本仓库 `7.x` 分支的默认版本 |
| 6.2.24 / 7.0.15 | BSD-3-Clause | ✅ | ✅ | 需 GCC ≥ 5.1（devtoolset） |
| 5.0.14 | BSD-3-Clause | ✅ | ✅ | 系统 GCC 4.8 即可编译，最省事 |

说明：

- **✅** = 本项目工具链（GCC 10.2）满足要求，可直接构建；产物运行要求 `glibc ≥ 2.17`。
- **安全更新（2026-12-08）**：8.12.2 / 8.10.5 / 8.8.6 / 8.6.10 / 8.4.10 / 8.2.13 修复了
  「客户端用户被删除或认证被撤销后，排队在 `MULTI`/`EXEC` 中或阻塞唤醒的命令仍以 default 用户执行」的 ACL 绕过。
  其中 **8.12.2 还额外修复**：Lua 调试器（`SCRIPT DEBUG`）跨 ACL 越权与 use-after-free、
  **Sentinel 把 hello 消息里的 runid/地址未加引号写入 `sentinel.conf` 导致可注入配置行（可致 RCE）**、
  Vector Sets 嵌套 JSON 导致崩溃。**Sentinel 那条只进 8.12 线**，用哨兵的项目建议升到 8.12.2。
  另 2026-12-04 的 8.10.4 / 8.8.5 / 8.6.9 / 8.4.9 / 8.2.12（HIGH）修了 TLS 握手挂起（>1024 连接）、
  特定 listpack 长度不可互读、`ZRANGESTORE` use-after-free，8.10.x 升级时请直接到 8.10.5。
- **安全更新（2026-10-26）**：8.10.3 / 8.8.4 / 8.6.8 / 8.4.8 / 8.2.11 / 7.4.12 / 7.2.17 修复了
  cluster 模式下经 cluster bus 传播超过 4GB 的 `PUBLISH`/`SPUBLISH` 消息时的堆缓冲区溢出。
  8.10.2 另修复了「事务内已排队命令在事务执行前被撤销 ACL 仍可访问键」与 cluster bus 缺少
  认证的问题（新增 `cluster-bus-port-protected-mode`，默认 `no`）。
- **仅核心（core-only）**：Redis 8.10 起官方源码包已捆绑 RediSearch / RedisJSON / RedisTimeSeries /
  RedisBloom / vector-sets 源码，**裸跑 `make` 会连带编译它们**，需要
  **LLVM 21 + Rust 1.94 + CMake 3.25~3.31.6**；本项目的 glibc 2.17 编译环境无法满足，
  因此 8.x 线固定 `make build redis` 只编核心。
  产物 = 完整核心：KV、持久化（RDB/AOF）、主从复制、Cluster、Sentinel、TLS、Lua/函数脚本。
  需要 JSON / Search / TimeSeries 等模块时，请在更高 glibc 基线的机器（如麒麟 V10 SP3 本机）自行编译并单独加载。
- **8.12 的构建脚本变化**：顶层 `Makefile` 的 `install` 变成 `make deploy`（`scripts/deploy.sh`）的别名，
  且默认会连带编译/安装所有随包模块；同时核心新增 `deps/croaring` 依赖。本项目已适配：
  `make build redis` 只编核心，安装改为 `make install redis SKIP_BUILD=1 PREFIX=...`（8.12+ 才走这条；
  8.10.x 及更早仍是 `make install PREFIX=...`）。
- Redis 官方自 8.x 起已不再把 CentOS / RHEL 7 列入测试矩阵；8.12.2 在本项目工具链下编译通过后
  仍建议先小范围验证。遇到编译报错可加 `--build-arg DEVTOOLSET=devtoolset-12`（GCC 12.2）重试。
- 构建任意版本：手动触发 CI，或本地 `./build.sh build 8.12.2`。

### Redis 许可说明（重要）

Redis 7.4 变更了许可，8.0 起又**加回** AGPLv3 选项。按版本区间：

| 版本区间 | 许可 | 是否 OSI 开源 |
|---|---|---|
| 7.2.x 及更早 | BSD-3-Clause | ✅ 是 |
| 7.4.x – 7.8.x | RSALv2 **或** SSPLv1（二选一） | ❌ 否 |
| **8.0.x 及以后** | RSALv2 / SSPLv1 **/ AGPLv3（三选一，由使用者选择）** | ⚠️ 仅 AGPLv3 是 |

> **"三选一"的含义**：Redis 8 源码同时提供三种许可，使用者（你或你的下游）**自己挑一种遵守**，
> 不是三重限制叠加。选择权在**使用者**，不在分发者。

对**不同角色**的实际影响：

| 你的角色 | 影响 | 建议 |
|---|---|---|
| **自建内网 Redis / 当业务基础设施用**（最常见） | **基本无影响**。三种许可都允许内部使用、修改、私有部署；限制针对的是"把 Redis 功能当托管服务对外售卖"。 | 任选一种，选 AGPLv3 最省合规沟通成本 |
| **把本项目产物再分发给别人**（本项目在做的事） | 三种许可都**允许分发**，但都要求**携带许可证原文、不得移除版权声明**。本项目产物包已自动附 `LICENSE.redis.txt`。 | 保留许可文件 + 注明来源即可 |
| **改了 Redis 源码并作为网络服务对外提供**（SaaS / 云厂商） | AGPLv3：须向使用者公开你修改后的完整源码（含"网络服务"条款）。<br>SSPLv1：连**提供该服务的整套管理栈**都要以 SSPL 公开。<br>RSALv2：非 copyleft，但**禁止**把 Redis 功能作为托管服务提供给第三方。 | 云厂商一般只能谈**商用许可**；禁用非 OSI 许可的组织选 **7.x（BSD）** |
| **把 Redis 嵌进闭源商业产品对外卖** | AGPLv3 / SSPLv1 的 copyleft 会牵连到你的产品；RSALv2 相对宽松但不得"商业化该软件本身"。 | 需法务评估，或买商用许可，或留在 **7.2.17（BSD）** |
| **企业政策禁用 AGPL / 要求 OSI 开源** | 8.x 只剩 RSALv2 / SSPLv1（均非 OSI 开源），可能过不了开源合规审查。 | 选 **7.2.17（BSD-3-Clause）**，或改用 Valkey（BSD-3-Clause 分支） |

**一句话结论**：

- 只是**自建自用 / 生产内网升级** → **8.12.2 放心用**，许可选 AGPLv3 最省事。
- 要**对外分发** → 带上许可证原文（本项目已自动处理，无需手工干预）。
- 要**做 Redis-as-a-Service 或嵌进闭源商业产品** → **不要依赖 8.x 的标准许可**，要么买商用许可，
  要么留在 **7.2.17（BSD）**（本仓库 `7.x` 分支）。

补充：

- Redis 8 起 RediSearch / RedisJSON / RedisTimeSeries / RedisBloom 已并入上游核心——但**与本项目"仅核心"构建无关**：
  本项目不编译这些模块，产物里没有它们，因此也不涉及它们的模块许可。
- AGPLv3 / SSPLv1 下**不能**搭配 Redis 的 Intel 优化（Leanvec / LVQ 二进制，其许可与二者不兼容）；
  本项目默认不启用该优化。
- 本项目自身代码为 **MIT**（见 `LICENSE`），与上游 Redis 的许可相互独立。

## 目录结构

```
.
├── Dockerfile                     # EL7（x86_64 / aarch64）编译环境，含归档源修复 + devtoolset-10
├── build-redis.sh                 # 容器内/目标机 参数化构建脚本（核心）
├── build.sh                       # 宿主机一键构建入口（本地有 Docker 时）
├── build-native.sh                # 目标机原生编译（麒麟/信创，无需 Docker）
├── install.sh                     # 一键安装/更新脚本（纯离线，随产物包分发）
├── deploy-sentinel.sh             # 单机哨兵拓扑部署与故障切换验证（测试用）
├── deploy-node.sh                 # 多机分角色部署：master / replica / sentinel，配置自动生成
├── .github/workflows/build.yml    # GitHub Actions 流水线（x86_64 + aarch64）
├── .cnb.yml                       # CNB (cnb.cool) 流水线（x86_64 + aarch64 双架构）
├── assets/
│   ├── redis.service              # systemd 单元模板
│   └── redis.conf.example         # 生产配置参考（含 ARM / 麒麟调优提示）
└── dist/                          # 构建产物输出目录
```

> 产物包（`redis-<版本>-<架构>.tar.gz`）是**自包含**的：除二进制外还包含
> `install.sh` / `deploy-node.sh` / `deploy-sentinel.sh` / `redis.service` / `redis.conf` /
> `LICENSE`（本项目 MIT）/ `LICENSE.redis.txt`（上游 Redis 许可证原文）/ `BUILD-INFO.txt`，
> 解压后即可离线一键安装，也能直接做多机分角色部署或单机哨兵测试。

## 快速开始

### 方式一：云端 CI 构建（推荐，无需本地 Docker）

- **GitHub Actions**：推送到 `main` 自动构建 x86_64 + aarch64 并发布到 `latest` Release；
  也可在 Actions 页面 **Run workflow** 手动指定任意版本 / 分配器 / 架构 / TLS。

  > ⚠️ 二进制**必须**在本仓库 Dockerfile 内编译——直接在 Ubuntu runner 上编译会链接 glibc 2.35+，无法在 CentOS 7.6（glibc 2.17）上运行。
  > aarch64 使用 GitHub 免费的原生 ARM runner（`ubuntu-24.04-arm`），无需 QEMU；若仓库为 private，请改回 `ubuntu-latest` + `qemu: "true"`。

- **CNB (cnb.cool)**：推送到 `main`/`master` 自动构建 **x86_64 + aarch64 双架构**并发布到 `latest`。
  两条架构流水线并行执行：x86_64 用 `cnb:arch:amd64` 节点，aarch64 用 CNB **原生 ARM 节点** `cnb:arch:arm64:v8`（非 QEMU）。

### 方式二：本地 Docker 构建

```bash
# 1a. 构建本机架构的编译镜像
./build.sh image

# 1b. 仅构建 aarch64 镜像（x86_64 主机需先注册 QEMU，脚本会自动处理）
./build.sh image aarch64

# 2a. 构建默认版本（8.12.2）本机架构产物
./build.sh build

# 2b. 指定版本 + 架构 + 分配器
./build.sh build 8.12.2 aarch64 auto

# 2c. 一次构建 x86_64 + aarch64 两套
./build.sh all 8.12.2

# 产物输出到 ./dist/redis-<版本>-<架构>/
```

等价的 `docker` 原生命令：

```bash
docker build -t redis-builder:el7 .

docker run --rm -v "$PWD/dist:/opt/dist" redis-builder:el7 \
  --redis-version 8.12.2 --malloc auto --smoke yes --output /opt/dist

# aarch64（需 QEMU 已注册：docker run --privileged --rm tonistiigi/binfmt --install arm64）
docker buildx build --platform linux/arm64 \
  --build-arg BASE_IMAGE=arm64v8/centos:7 -t redis-builder:el7-arm --load .
docker run --rm --platform linux/arm64 -v "$PWD/dist:/opt/dist" redis-builder:el7-arm \
  --redis-version 8.12.2 --output /opt/dist
```

### 方式三：目标机原生编译（麒麟 / 信创推荐）

在麒麟 V10 SP3（或同版本机器）上直接编译，产物与本机 glibc / OpenSSL / systemd 完全一致，
是 **TLS 场景与离线环境**下最稳妥的方式：

```bash
# 1. 上传仓库到目标机（或 git clone 内网镜像）
# 2. 若本机 gcc 版本不足（麒麟 V10 SP3 自带 GCC 7.3，通常够用），脚本会给出升级提示
./build-native.sh

# 指定版本 / 分配器 / 开启 TLS
./build-native.sh 8.12.2 jemalloc yes

# 需要脚本代为安装依赖（yum/dnf/apt）
./build-native.sh --install-deps
```

脚本会自动探测 `OS / glibc / gcc / 页大小` 并给出针对性提示（例如 64KB 页时自动启用
`--with-lg-page=16`）。

## 构建参数

| 命令行参数 | 环境变量 | 默认值 | 说明 |
|---|---|---|---|
| `--redis-version` | `REDIS_VERSION` | `8.12.2` | Redis 版本号 |
| `--prefix` | `REDIS_PREFIX` | `/usr/local` | `make install PREFIX=` 安装前缀 |
| `--output` | `OUTPUT_DIR` | `/opt/dist` | 产物输出目录 |
| `--malloc` | `REDIS_MALLOC` | `auto` | `auto` \| `jemalloc` \| `libc` |
| `--tls` | `REDIS_TLS` | `no` | 编译 TLS 支持（Redis ≥ 6.0，需 `openssl-devel`） |
| `--systemd` | `REDIS_SYSTEMD` | `no` | 编译 systemd 支持（需 `systemd-devel`） |
| `--modules` | `REDIS_MODULES` | `no` | 仅 8.0~8.8 有效；**8.10+ 传 `yes` 会直接报错**并说明原因（bundled modules 需 LLVM 21 + Rust 1.94 + CMake 3.25~3.31.6，glibc 2.17 环境不可行） |
| `--lg-page` | `REDIS_LG_PAGE` | aarch64=`16`，x86_64=`12` | jemalloc 最大页大小 log2（Redis ≥ 7.0） |
| `--prog-suffix` | `REDIS_PROG_SUFFIX` | （空） | `PROG_SUFFIX`，程序名后缀 |
| `--jobs` | `REDIS_JOBS` | `nproc` | 编译并行数 |
| `--source-url` | `REDIS_SOURCE_URL` | （空） | 覆盖源码下载地址（内网离线镜像） |
| `--smoke` | `REDIS_SMOKE` | `yes` | 构建后执行 PONG 冒烟测试 |

Docker 镜像层可覆盖参数：`OS_MIRROR`（归档镜像）、`VAULT_PREFIX`、`DEVTOOLSET`、`DEVTOOLSET_MIRROR`（devtoolset 主源，默认 CDN）、`DEVTOOLSET_MIRROR_FALLBACK`（devtoolset 备用源）、`INSTALL_OPT_DEPS`。

## ARM64 / 银河麒麟专项说明

### 1. 页大小（最容易踩的坑）

ARM64 服务器常见 **64KB 页**，而 jemalloc 会把编译机页大小作为支持上限写死进二进制，
在 64KB 页机器上启动会报：

```
<jemalloc>: Unsupported system page size
zmalloc: Out of memory trying to allocate 48 bytes
```

确认目标机页大小：

```bash
getconf PAGESIZE      # 4096 或 65536
```

本项目的处理：

| 场景 | 处理 |
|---|---|
| Redis ≥ 7.0 + aarch64 | 自动加 `JEMALLOC_CONFIGURE_OPTS="--with-lg-page=16"` → 同时支持 4KB / 64KB 页 |
| Redis < 7.0 + aarch64 | 该变量不存在，自动改用 `libc` 分配器（安全优先） |
| 仍需绝对保险 | 显式 `--malloc libc`，彻底规避页大小问题（内存碎片率略高） |

### 2. TLS 与 aarch64 的注意事项

容器内（EL7）编译 TLS 会链接 **OpenSSL 1.0.2k（`libssl.so.10`）**，
而麒麟 V10 SP3 / UOS 等系统自带 **OpenSSL 1.1.1（`libssl.so.1.1`）**，
libssl 主版本不同 → 产物在目标机上会因缺少 `libssl.so.10` 而无法启动。

因此：

- aarch64 产物**默认关闭 TLS**（`--tls no`），此时不依赖任何 OpenSSL，可在任意 aarch64 系统运行；
- 若必须启用 TLS，**请在目标机上使用 `build-native.sh --tls yes` 原生编译**，让其链接本机 OpenSSL；
- 或参考思路：静态编入 OpenSSL 源码（本项目暂未内置该选项，如需可提 Issue）。

### 3. 鲲鹏 920 编译优化（可选）

鲲鹏 920 具备 `crc32 / aes / sha1 / sha2 / pmull` 硬件加速指令。默认 `-O2` 下编译器会自动
向量化；如需显式启用，可在构建时追加：

```bash
make ... CFLAGS="-march=armv8-a+crc -O2"
```

## 版本语义：主线 vs 稳定版

| 触发方式 | 场景 | 构建内容 | Release |
|---|---|---|---|
| push 到 `main` / `master` | **主线版本（8.x 线）** | 默认版本 8.12.2（x86_64 + aarch64） | `latest`（滚动覆盖）**+ `vRedis-8.12.2`（按版本独立）** |
| git tag `vRedis-x.y.z` | **稳定版** | 仅该版本（x86_64 + aarch64） | tag 同名 Release（固化） |
| GitHub 手动触发 | 任意版本/分配器/架构 | 按输入构建 | `vRedis-{版本}` |

**每个版本都有自己的 Release**：主线构建除更新滚动 `latest` 外，还会创建（或更新）`vRedis-<版本>`，
所以 `vRedis-8.12.2`、`vRedis-7.2.17` 各自是一个独立标签，可以直接按版本下载与回滚；
滚动 `latest` 只保留**当前默认版本**的两个架构产物，不会混入历史版本。

```bash
# 发布稳定版 Redis 8.12.2
git tag vRedis-8.12.2 && git push --tags

# 更新稳定版（同版本重打 tag）
git tag -f vRedis-8.12.2 && git push --force --tags
```

## 一键安装 / 更新（推荐）

产物包自带 `install.sh`，**纯离线**（不联网、不依赖 curl/wget，适合内网与信创环境）。
它会自动识别当前目录的产物包，并与本机已安装版本比对，据此决定安装还是更新：

```bash
# 1) 解压产物包（在目标机执行）
tar xzf redis-8.12.2-aarch64.tar.gz
cd redis-8.12.2-aarch64

# 2) 一键安装 / 更新
sudo ./install.sh

# 只想看会不会装、装什么版本（不做任何改动）
./install.sh --check
```

脚本的版本门禁：

| 情况 | 动作 |
|---|---|
| 未安装 Redis | 全新安装 |
| 包内版本 > 已安装 | **更新**（旧二进制备份到 `/var/backups/redis-<时间戳>/`） |
| 包内版本 = 已安装 | 提示无需更新（同版本不同构建会额外提示） |
| 包内版本 < 已安装 | **默认拒绝**降级（需 `--force` 显式放行） |

安装内容：二进制 → `<prefix>/bin`（默认 `/usr/local/bin`）、配置 → `/etc/redis/redis.conf`、
systemd 单元 → `/etc/systemd/system/redis.service`（自动 `enable`）、运行用户 `redis` 及
数据/日志目录；最后用临时端口做一次 PING→PONG 冒烟测试。

常用参数：`--pkg <包>`、`--from <路径>`、`--dir <目录>`、`--prefix <目录>`、`--force`、
`--check`、`--no-systemd`、`--no-config`、`--uninstall`（完整说明见 `./install.sh --help`）。

> 未解压时也可直接安装：`sudo ./install.sh --from redis-8.12.2-aarch64.tar.gz`

## 哨兵模式测试部署（一台机器验证 1 主 2 从 3 哨兵）

`deploy-sentinel.sh` 用产物包在一台机器上拉起完整哨兵拓扑，并自动验证「复制 → 哨兵发现 →
主从切换」，适合升级前在测试机上确认二进制可用、故障切换正常。默认端口刻意避开标准值
（数据 `16379,16380,16381`，哨兵 `26379,26380,26381`），不会与机器上已有 Redis 冲突；
端口和实例数量都可以用 `--ports` / `--sentinel-ports` 改。

```bash
# 部署 + 完整验证（含一次 SENTINEL FAILOVER），端口用默认值
sudo ./deploy-sentinel.sh --pkg redis-8.12.2-x86_64.tar.gz

# 自定义端口：第一个是主库，其余是从库；逗号或空格分隔都可以
sudo ./deploy-sentinel.sh --pkg redis-8.12.2-x86_64.tar.gz \
  --ports 16379,16380,16381 --sentinel-ports 26379,26380,26381

# 只要 1 主 1 从 1 哨兵（quorum 自动取多数派，这里为 1）
sudo ./deploy-sentinel.sh --pkg redis-8.12.2-x86_64.tar.gz \
  --ports 16379,16380 --sentinel-ports 26379

# 只验证拓扑与复制，不做切换
sudo ./deploy-sentinel.sh --pkg ./redis-8.12.2-x86_64 --no-failover

# 查看当前拓扑 / 清理（端口自动沿用部署时记录在 basedir/topology.conf 的值）
./deploy-sentinel.sh --status
sudo ./deploy-sentinel.sh --cleanup
```

部署时会把选定的端口写进 `<basedir>/topology.conf`，所以 `--status` / `--cleanup` 不带
`--ports` 也能对上自定义拓扑；想换端口重新部署时显式传新值即可。

脚本依次检查：从库 `master_link_status:up`、从库拒绝写入（`READONLY`）、哨兵看到的从库数量
与 `--ports` 一致、切换后新主库可写且数据不丢、旧主库降级并从库重连新主库（等收敛后再打印拓扑表）。
任一项失败都会打印对应实例的日志尾部并退出非 0。
启用密码认证加 `--password <pass>`，哨兵侧会自动配置 `auth-pass`。

> 这是**测试用**拓扑：全部实例监听 `127.0.0.1`、关闭 RDB/AOF，只验证二进制与切换流程本身。
> 生产环境必须把数据节点与哨兵分散到多台机器，见下一节。

## 生产哨兵拓扑（多机部署）

`deploy-sentinel.sh` 把 6 个实例塞在一台机器上，用端口区分——它能证明「这个二进制复制、选主、
切换都正常」，但**不能**当作生产拓扑。单机上 3 个哨兵共享同一个内核、同一块网卡、同一个电源：
进程级故障能扛，机器级故障直接全灭，quorum 也就失去意义。

### 懒人模式：一条命令一个角色（`deploy-node.sh`）

`redis.conf` / `sentinel.conf` / systemd 单元都由脚本按当前环境生成，只需要告诉它「角色 + 密码 +
端口」。以下是完整的三机流程，逐条复制即可：

```bash
# ① A 机（主库）：只需要密码和端口
sudo ./deploy-node.sh master --password 'YourPass' --port 6379
#   脚本会打印出后面两条命令（IP 已自动填好），直接复制到 B、C 上执行

# ② B、C 机（从库）
sudo ./deploy-node.sh replica --master-host <A的IP> --password 'YourPass'

# ③ A、B、C 三台都执行（哨兵）
sudo ./deploy-node.sh sentinel --master-host <A的IP> --password 'YourPass' --quorum 2
```

**自动优化的部分**（全部按当前机器实测值推算，并在执行前打印出来）：

| 项目 | 依据 | 规则 |
|---|---|---|
| `maxmemory` | `/proc/meminfo` | 整机内存 60%（单机测试模式按实例数分摊），可用 `--maxmemory` 覆盖 |
| `io-threads` | `nproc` | ≥ 4 核才启用，取核数一半、上限 8，并打开 `io-threads-do-reads` |
| 持久化 | 固定策略 | AOF `everysec` + RDB 兜底快照（`3600 1 / 300 100 / 60 10000`） |
| 主从 | 固定策略 | `repl-diskless-sync yes`、`repl-backlog-size 64mb`、只读从库 |
| `replica-announce-ip` | 自动探测内网 IP | NAT / 云主机下让哨兵与从库拿到可达地址（可 `--announce-ip` 覆盖） |
| THP / `overcommit_memory` | 内核当前值 | 不合规时给出精确的修改命令提示 |
| 文件句柄 | systemd 单元 | `LimitNOFILE=65535`；`RuntimeDirectory` 自动创建 `/run/redis-<port>` |

其它常用参数：`--bind-ip`（默认自动探测的内网 IP + 127.0.0.1）、`--policy`（`maxmemory-policy`，
默认 `noeviction`，纯缓存可给 `allkeys-lru`）、`--master-name`、`--no-start`、`--dry-run`（只打印
将要写入的配置，不落盘）、`--force`（覆盖已有配置，会先备份）。

关于二进制：脚本会用**包里的**还是机器上已有的？给了 `--pkg` 就以**包为准**——脚本把「版本 + 构建号」
一起比对（同版本不同时间构建出来的 `build=` 不同），一致才跳过，不同则覆盖安装并打印
`替换 8.12.2/9ef446f7699b27e5 -> 7.2.17/72db2533c8c6723a` 这样的明细；没给 `--pkg` 时会打印
一行「使用机器上已有的 redis-server（版本/构建号）」，不会有黑盒跳过。部署前还会先连一下主库，
把「连不上 / 密码不对 / 连到的其实是一台哨兵」这三种常见填错直接指出来。

日常运维也用同一个脚本：

```bash
sudo ./deploy-node.sh status              # 列出本机实例、端口、角色、主从链路状态
sudo ./deploy-node.sh uninstall           # 停服并禁用（保留配置与数据）
sudo ./deploy-node.sh uninstall --purge    # 连配置与数据一起删掉
```

### 故障切换演练（`failover`）

部署完跑一次，验证「主库挂了业务能自动切」真的成立。脚本会自动做完整套校验：
写探针键并等它复制到位 → 触发切换 → 确认新主可写且数据没丢 → 等旧主降级、从库改指向新主 →
打印新旧主库与 `config-epoch`。

```bash
# 方式一：主动切换（不停进程，任何一台机器都能执行）
sudo ./deploy-node.sh failover --password 'YourPass' --sentinel-port 26379 --method active

# 方式二：真停主库（最接近真实故障，必须在**主库本机**执行）
sudo ./deploy-node.sh failover --password 'YourPass' --sentinel-port 26379 --method kill
#   加 --keep-down 则切换后不把原主库拉回来
```

其它参数：`--sentinel-host`（默认 127.0.0.1）、`--master-name`（默认 mymaster）、
`--timeout <秒>`（默认 120）。

演练时脚本会主动拦住两种「结论不可信」的情况：主库本来就已经是 `s_down`/`odown`，
以及**哨兵还在处理上一次切换**（`flags` 含 `failover_in_progress`）——后者是连续两次演练
最容易踩的坑，建议两次演练间隔 1~2 分钟（`failover-timeout=60s`，哨兵需要时间收敛）。
如果等待超时，脚本会把**每台哨兵各自看到的主库地址**打印出来，一眼看出是谁卡住了。

> 客户端要用哨兵发现主库。演练后主库 IP 会变，写死 IP 的客户端会连不上——这本身也是一次
> 「客户端配置是否正确」的检验。

> **单机测试环境必须先声明**。一台机器上跑多个实例时，内存要按实例数分摊、端口也要避开
> 6379/26379，所以必须显式加 `--single-host`（或用 `single` 子命令），否则脚本按「一机一实例」
> 的生产假设调优：
>
> ```bash
> sudo ./deploy-node.sh master --single-host --port 16379 --password 'p'
> sudo ./deploy-node.sh replica --single-host --port 16380 --master-port 16379 --password 'p'
> sudo ./deploy-node.sh sentinel --single-host --port 26379 --master-port 16379 --password 'p'
> sudo ./deploy-node.sh single --password 'p'    # 一条命令拉起 1 主 2 从 3 哨兵
> ```

**注意**：`--password` 是必填项。哨兵自己也会带上这个密码——否则 `protected-mode` 会拒掉
来自其它哨兵的（非 loopback）连接，三台哨兵互相不可见就永远凑不齐 quorum，主库挂了也不会切换。

### 推荐布局（3 台起步，每台 1 Redis + 1 Sentinel）

```
                客户端（用哨兵发现主库，不直连 IP）
                            │
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
  ┌───────────┐       ┌───────────┐       ┌───────────┐
  │  node-a   │       │  node-b   │       │  node-c   │
  │ redis 6379│◀─────▶│ redis 6379│◀─────▶│ redis 6379│
  │  master   │  复制  │  replica  │  复制  │  replica  │
  │ sentinel  │◀─────▶│ sentinel  │◀─────▶│ sentinel  │
  │   26379   │  互探  │   26379   │  互探  │   26379   │
  └───────────┘       └───────────┘       └───────────┘
```

- `sentinel monitor mymaster <node-a> 6379 2`：quorum=2，任意一台宕机后剩下两台仍能授权选主；
  只有两台同时失联才会停止自动切换（这正是防止脑裂的设计）。
- 哨兵总数取**奇数**（3 或 5），quorum 取多数派；哨兵之间必须两两可达（26379 要放通）。
- 不要把哨兵和数据节点堆在同一批机器上：理想情况是 3 台机器各跑 1 Redis + 1 Sentinel（故障域均衡），
  或数据 3 台 + 哨兵 3 台分开。

### 各节点配置要点

主库 `node-a` 的 `redis.conf`：

```conf
bind 10.0.0.11              # 内网地址；多网卡时绑定内网那张
port 6379
protected-mode yes
requirepass <pass>
masterauth <pass>           # 自己变成从库后，用它连新主库
appendonly yes
dir /var/lib/redis
logfile /var/log/redis/redis.log
```

从库 `node-b` / `node-c` 在此基础上只多一行：

```conf
replicaof 10.0.0.11 6379
```

三个哨兵的 `sentinel.conf` 内容相同（只有自身端口 / 路径不同）：

```conf
port 26379
bind 0.0.0.0
daemonize yes
dir /var/lib/redis-sentinel
logfile /var/log/redis/sentinel.log
sentinel monitor mymaster 10.0.0.11 6379 2
sentinel auth-pass mymaster <pass>
sentinel down-after-milliseconds mymaster 5000
sentinel failover-timeout mymaster 60000
sentinel parallel-syncs mymaster 1
requirepass <sentinel-pass>   # 只保护哨兵自身的 SENTINEL 命令，可与 Redis 密码不同
```

几个必须注意的点：

- `masterauth` 不能省。切换后老主库会被哨兵改成新主库的从库，没有它同步会一直失败。
- `sentinel monitor` 里写的地址必须是**其它哨兵也访问得到**的地址；NAT / 容器 / 云主机
  场景用 `sentinel announce-ip <ip>`、`sentinel announce-port <port>` 显式声明对外地址。
- 哨兵会**重写自己的配置文件**（记录 epoch、已知哨兵、已知从库），所以文件必须可写，
  不要放进只读挂载或配置管理工具的「每次强制覆盖」流程里。
- 客户端**不要写死主库 IP**：用支持哨兵的客户端（Jedis / Lettuce / ioredis / redis-py 的
  Sentinel 模式）通过 `SENTINEL get-master-addr-by-name` 发现当前主库；或者在前置 VIP /
  HAProxy 上做健康检查转发。

### 手工部署（不想用脚本时照做即可，以 3 台为例：1 主 + 2 从 + 3 哨兵）

> 上面 `deploy-node.sh` 做的就是这里列的事情：生成配置、写 systemd 单元、启动并验证。
> 想自己掌控每一步（或用 Ansible 之类的配置管理）时按本节手工操作。

约定（按自己环境替换 IP / 密码）：

| 机器 | 角色 |
|---|---|
| `10.0.0.11` (node-a) | Redis 主库 + Sentinel |
| `10.0.0.12` (node-b) | Redis 从库 + Sentinel |
| `10.0.0.13` (node-c) | Redis 从库 + Sentinel |

三台机器上的口令统一为 `<pass>`；哨兵监控名统一用 `mymaster`。

**第 1 步：三台机器都装二进制**（产物包里有 `install.sh`）

```bash
tar xzf redis-8.12.2-x86_64.tar.gz
cd redis-8.12.2-x86_64
sudo ./install.sh        # 装二进制 + /etc/redis/redis.conf + systemd 单元，不会自动启动
```

**第 2 步：配置并启动主库（只在 node-a）**

```bash
sudo vi /etc/redis/redis.conf
```
```conf
bind 0.0.0.0
protected-mode yes
requirepass <pass>
masterauth <pass>        # 切换后自己会变成从库，必须能连新主库
appendonly yes
replica-announce-ip 10.0.0.11   # 让哨兵/从库看到可达地址，NAT 环境尤其重要
```
```bash
sudo systemctl start redis
redis-cli -a '<pass>' ping        # PONG
```

**第 3 步：配置并启动两个从库（node-b / node-c）**

在第 2 步的配置基础上，只多一行 `replicaof`：

```bash
echo 'replicaof 10.0.0.11 6379' | sudo tee -a /etc/redis/redis.conf
# 同时把 replica-announce-ip 改成各自的本机内网 IP（10.0.0.12 / 10.0.0.13）
sudo systemctl start redis

redis-cli -a '<pass>' info replication | grep -E 'role|master_link_status|master_host'
# 期望 role:slave、master_link_status:up
```

回到主库确认：

```bash
redis-cli -a '<pass>' info replication | grep connected_slaves   # connected_slaves:2
redis-cli -a '<pass>' set demo hello && redis-cli -a '<pass>' -h 10.0.0.12 get demo
```

**第 4 步：三台机器各起一个哨兵**

哨兵配置文件（三台内容相同，只有 `dir` / 端口可不同）：

```bash
sudo mkdir -p /var/lib/redis-sentinel
sudo tee /etc/redis/sentinel.conf >/dev/null <<'EOF'
port 26379
bind 0.0.0.0
daemonize no
dir /var/lib/redis-sentinel
sentinel monitor mymaster 10.0.0.11 6379 2
sentinel auth-pass mymaster <pass>
sentinel down-after-milliseconds mymaster 5000
sentinel failover-timeout mymaster 60000
sentinel parallel-syncs mymaster 1
EOF
sudo chown redis:redis /etc/redis/sentinel.conf
sudo chown -R redis:redis /var/lib/redis-sentinel
```

哨兵 systemd 单元（产物包**没有**附带，需自己创建一次）：

```bash
sudo tee /etc/systemd/system/redis-sentinel.service >/dev/null <<'EOF'
[Unit]
Description=Redis Sentinel
After=network.target

[Service]
Type=simple
User=redis
Group=redis
ExecStart=/usr/local/bin/redis-server /etc/redis/sentinel.conf --sentinel
Restart=always
LimitNOFILE=10032

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload
sudo systemctl enable --now redis-sentinel
```

> 三台错开几秒启动，避免哨兵同时进入选举。哨兵会**改写** `sentinel.conf`（记录 epoch、
> 已知哨兵与从库），所以该文件必须对 `redis` 用户可写，也不要交给「每次强制还原」的
> 配置管理流程。

**第 5 步：确认拓扑**

```bash
redis-cli -p 26379 sentinel master mymaster       # num-slaves 2、flags master
redis-cli -p 26379 sentinel replicas mymaster     # 两个从库的 ip/port
redis-cli -p 26379 sentinel sentinels mymaster    # 另外两个哨兵（约 10s 内出现）
```

**第 6 步：故障演练（务必在业务低峰做）**

```bash
# 1) 停掉主库
sudo systemctl stop redis            # 在 node-a 上

# 2) 5~10 秒后（down-after 5s + 选举），在任意哨兵上查新主
redis-cli -p 26379 sentinel get-master-addr-by-name mymaster
# 期望返回 10.0.0.12 或 10.0.0.13

# 3) 新主应为 master，另一个从库仍在同步
redis-cli -h 10.0.0.12 -a '<pass>' info replication | grep -E 'role|connected_slaves'

# 4) 把原主库拉起来，它会自动作为从库加入
sudo systemctl start redis           # 在 node-a 上
redis-cli -a '<pass>' info replication | grep role      # role:slave
```

**网络放通**

| 方向 | 端口 | 用途 |
|---|---|---|
| 数据节点之间 | 6379 | 主从复制 |
| 哨兵 ↔ 哨兵、客户端 ↔ 哨兵 | 26379 | 互相发现、客户端查询主库 |
| 客户端 → 数据节点 | 6379 | 实际读写 |

不要把 6379 / 26379 直接暴露到公网：能连哨兵就等于能改你的拓扑。

**客户端接入**（不要写死主库 IP，用哨兵模式）

```python
# Python
from redis.sentinel import Sentinel
sentinel = Sentinel([("10.0.0.11", 26379), ("10.0.0.12", 26379), ("10.0.0.13", 26379)],
                    password="<pass>", socket_timeout=0.5)
master = sentinel.master_for("mymaster", password="<pass>")
print(master.get("demo"))
```

```javascript
// Node.js (ioredis)
const Redis = require("ioredis");
const client = new Redis({
  sentinels: [{ host: "10.0.0.11", port: 26379 },
              { host: "10.0.0.12", port: 26379 },
              { host: "10.0.0.13", port: 26379 }],
  name: "mymaster",
  password: "<pass>",
});
```

### 与脚本的分工

| 场景 | 用什么 |
|---|---|
| 编译产物、装包、单机冒烟 | `install.sh` |
| **多机分角色部署（生产推荐）** | `deploy-node.sh master / replica / sentinel`（配置自动生成 + systemd 托管） |
| 单机拉起 1 主 2 从 3 哨兵，验证二进制与切换流程 | `deploy-sentinel.sh`（或 `deploy-node.sh single`） |
| 自定义拓扑 / 接入现有配置管理 | 按本节手工配置，脚本不负责多机分发 |

`deploy-node.sh` 在测试机上跑通过完整流程：三台角色部署 → 哨兵互相发现 → 停掉主库后
`+odown` → `+switch-master` 切到从库 → 原主库自动降级为从库并重新同步。
`deploy-sentinel.sh` 模拟不了跨机器网络分区、时钟偏差、整机断电这类故障——这些只能在多机环境验证。

## 升级流程（线上操作参考）

> ⚠️ **与 nginx 不同：Redis 没有 `kill -USR2` 式的二进制热升级**。替换二进制必须重启进程，
> 因此升级方案取决于部署形态。**任何操作前先备份 `dump.rdb` / `appendonlydir/` 与 `redis.conf`。**

### 第 0 步：跨大版本先校验配置兼容性（必做）

Redis 7 把一批 `*-ziplist-*` 参数改名为 `*-listpack-*`，**旧的配置项会导致新进程直接启动失败**：

| Redis 5 / 6 旧配置 | Redis 7+ 新配置 |
|---|---|
| `hash-max-ziplist-entries` | `hash-max-listpack-entries` |
| `hash-max-ziplist-value` | `hash-max-listpack-value` |
| `zset-max-ziplist-entries` | `zset-max-listpack-entries` |
| `zset-max-ziplist-value` | `zset-max-listpack-value` |
| `list-max-ziplist-size` | `list-max-listpack-size` |

用**新二进制 + 临时端口**先验证配置能否被解析（Redis 无 `nginx -t`，用临时实例代替）：

```bash
# 用新二进制以临时端口起一个实例，只验证配置，确认无误后立刻关掉
/opt/redis-new/bin/redis-server /etc/redis/redis.conf \
  --port 16399 --daemonize yes --pidfile /tmp/redis-test.pid --logfile /tmp/redis-test.log
sleep 1
/opt/redis-new/bin/redis-cli -p 16399 -a '<password>' info server | grep redis_version
/opt/redis-new/bin/redis-cli -p 16399 -a '<password>' shutdown nosave
# 若配置有误，/tmp/redis-test.log 会给出具体行号与错误原因
```

同时用新二进制校验数据文件：

```bash
/opt/redis-new/bin/redis-check-rdb /var/lib/redis/dump.rdb
/opt/redis-new/bin/redis-check-aof /var/lib/redis/appendonlydir/appendonly.aof.manifest
```

### 方案 A：单机（可接受秒级中断）

```bash
# 1. 备份
sudo cp -a /usr/local/bin/redis-server /usr/local/bin/redis-server.bak.$(date +%Y%m%d)
sudo cp -a /var/lib/redis/dump.rdb /var/lib/redis/dump.rdb.bak.$(date +%Y%m%d)
redis-cli -a '<password>' bgsave && sleep 2      # 落盘最新数据

# 2. 停服
sudo systemctl stop redis

# 3. 替换二进制（只换可执行文件，配置与数据目录不动）
sudo cp dist/redis-8.12.2-x86_64/redis-server  /usr/local/bin/redis-server
sudo cp dist/redis-8.12.2-x86_64/redis-cli     /usr/local/bin/redis-cli
sudo cp dist/redis-8.12.2-x86_64/redis-sentinel /usr/local/bin/redis-sentinel 2>/dev/null || true

# 4. 启动并验证
sudo systemctl start redis
redis-cli -a '<password>' ping                  # 期望 PONG
redis-cli -a '<password>' info server | grep redis_version
```

### 方案 B：主从 / Sentinel / Cluster（滚动升级，业务基本无感）

```bash
# 1. 逐个升级【从库】：停 -> 换二进制 -> 起 -> 确认 SYNC 正常
redis-cli -h <replica-ip> -a '<password>' info replication | grep master_link_status

# 2. 触发一次主从切换（Sentinel 自动 failover，或手动）
redis-cli -a '<password>' REPLICAOF NO ONE      # 旧主库手动降级
# 或将新升级完成的从库提升为主库后，让旧主库指向新主库

# 3. 升级原主库（此时它是从库角色，可安全重启），完成后恢复原拓扑

# 4. Cluster：逐节点升级，先升级所有从节点，再对主节点执行
#    CLUSTER FAILOVER（手动故障转移），每升一个节点观察 cluster info 状态
```

### 回滚

```bash
# 单机：换回备份二进制后再启动
sudo systemctl stop redis
sudo cp /usr/local/bin/redis-server.bak.20260910 /usr/local/bin/redis-server
sudo systemctl start redis
# 若数据异常，用备份的 dump.rdb 覆盖（务必先停服）
```

> ⚠️ **降级注意**：Redis 7.x 默认使用 **multi-part AOF**（`appendonlydir/` 目录）。从 7.x
> 降级回 6.x 时，旧版本不认识该目录结构，回滚前需先 `CONFIG SET appendonly no` 并用 RDB
> 恢复，或按官方文档转换 AOF。**跨大版本升级前请确认回滚路径可用。**

## 兼容性与已知问题

- **软件源**：CentOS 7 已 EOL，`vault.centos.org` 在部分网络（含国内政务内网）返回 403；
  本项目默认使用国内归档镜像重建源，已实测可用：阿里云（默认）、清华 TUNA、华为云、腾讯云。
  可通过 `--build-arg OS_MIRROR=<镜像根地址>` 切换，内网可指向自建镜像站。
- **devtoolset 源**：`devtoolset-9 / 10 / 12` 在 x86_64 与 aarch64 上均由 CentOS buildlogs
  归档提供（含 repodata，可直接作为 yum 源）；`devtoolset-11` 无归档，故默认用 `-10`。
  ⚠️ **必须使用 CDN 域名 `buildlogs.cdn.centos.org`**：主域名 `buildlogs.centos.org` 会对
  RPM 包返回 **302 跳转**到 CDN，而 CentOS 7 自带的 yum 不跟随 302，会报
  `HTTP Error 302 - Found` / `No more mirrors to try` 导致镜像构建失败（该 302 时有时无，
  属间歇性故障）。本项目默认源已改为 CDN，并可通过 `--build-arg DEVTOOLSET_MIRROR=`、
  `DEVTOOLSET_MIRROR_FALLBACK=` 自定义主源与备用源（主源失败时自动回退）。
- **TLS 默认关闭**：容器内 OpenSSL 为 1.0.2k，产物会链接 `libssl.so.10`，在 glibc/OpenSSL
  较新的系统（如麒麟 V10）上可能缺少该库。需要 TLS 请用 `build-native.sh --tls yes` 原生编译，
  或先确认目标机存在 `libssl.so.10`。
- **Redis 5.0.x** 不支持 `BUILD_TLS`（TLS 自 6.0 引入），脚本会自动忽略该选项。
- **Redis 8.x 内置模块固定不编译**（core-only）：Redis ≥ 8.10 的随包模块（Query Engine /
  RedisJSON / TimeSeries / vector-sets 等）需要 **LLVM 21 + Rust 1.94 + CMake 3.25~3.31.6**，
  与本工程 glibc 2.17 的编译基线冲突，因此 ≥ 8.10 传 `--modules yes` 会直接报错退出。
  产物为完整核心：KV、持久化（RDB/AOF）、主从、Cluster、Sentinel、TLS、脚本。
- **`make` 需要 GNU make ≥ 3.81**：EL7 自带 3.82，满足要求。
- **bash 4.2 陷阱**（CentOS 7）：`set -u` 下避免 `${VAR:-$(cmd)}` 写法与空数组展开，脚本已处理。
- **产物文件权限（易踩的坑）**：个别版本源码包内的文件权限并不规整 —— 例如 **Redis 8.10 的
  `redis.conf` 是 `0600`**（owner-only）。若用 `cp -a` 原样带入产物目录，打包者或解包用户
  只要不是 root，`tar` 就会报 `Permission denied`（GNU tar 退出码 2）而整体失败。
  构建脚本已做归一化：`redis.conf.default` 显式设为 `0644`，并在收尾阶段对整个产物目录执行
  `chmod -R a+rX`（只补读权限，不给二进制额外开放执行位）。

## 冒烟测试

每次构建脚本都会自动执行以下检查，结果写入产物目录的 `BUILD-INFO.txt`：

1. `redis-server --version`（确认版本号与 `malloc=` 标识）
2. 二进制 `GLIBC_*` 符号版本上限（`objdump -T`，用于确认目标机 glibc 是否满足）
3. `ldd` 动态依赖清单
4. **真实启动一次实例并执行 `PING`，要求返回 `PONG`**，随后 `SHUTDOWN NOSAVE`

CI 中还会额外校验 tar 包完整性并输出产物清单。

## 贡献指南

欢迎参与贡献！请：

1. Fork 本仓库并创建功能分支。
2. 修改 shell 脚本后执行 `bash -n <脚本>` 做语法检查。
3. 保持 GitHub Actions 与 CNB 两条流水线的默认版本一致；CNB 为双架构并行流水线，
   改动 `.cnb.yml` 时注意 `runner` 只能在流水线级别、发布步骤必须保持幂等与并发安全。
4. 提交 Pull Request，说明改动内容与验证情况（平台 / 架构 / 版本 / 操作步骤）。

## 开源协议

[MIT](LICENSE) © JackCh3n

> 本项目仅包含构建脚本，**不包含 Redis 源码**。构建产物遵循对应 Redis 版本的许可协议
> （见上文「Redis 许可说明」）。

---

# English

**Build Redis binaries inside a Docker-simulated CentOS 7.6.1810 environment for production upgrades.**

Produces both **x86_64** (CentOS 7.6 / 7.9) and **aarch64** (Kylin V10 SP3 / Kunpeng 920) artifacts.

## Overview

Production often needs a **Redis version the distro repo doesn't ship** (CentOS 7 stuck on Redis 3.x), while domestic/regulated environments (Kylin V10 SP3 on Kunpeng 920) demand **auditable, reproducible** binaries. This project mirrors the production toolchain inside Docker and builds drop-in Redis binaries on demand.

Unlike nginx, Redis has far fewer dynamic dependencies but much stricter compiler requirements:

| Item | Detail |
|---|---|
| **CentOS 7's stock GCC 4.8.5 cannot build Redis ≥ 6.0** | Redis 6.0+ uses C11 atomics (`<stdatomic.h>`), requiring GCC ≥ 4.9 (≥ 5.3 recommended) |
| Fix | Install **devtoolset-10 (GCC 10.2)** in the image; artifacts still only require **glibc 2.17** |
| ARM64 page-size trap | jemalloc bakes the build host's page size into the binary; on 64KB-page hosts it aborts with `unsupported system page size`. On aarch64 we build with `--with-lg-page=16`, supporting **both 4KB and 64KB pages** |

## Support matrix

### Build environment

| Arch | Base image | Toolchain | glibc requirement | Runs on |
|---|---|---|---|---|
| **x86_64** | `centos:7.6.1810` | devtoolset-10 (GCC 10.2) | ≥ 2.17 | CentOS 7.6 / 7.9 and later |
| **aarch64** | `arm64v8/centos:7` | devtoolset-10 (GCC 10.2) | ≥ 2.17 | **Kylin V10 (SP1/SP2/SP3)**, UOS, openEuler, CentOS/Rocky/Alma 8+, Ubuntu 20.04+, Debian 10+ |

> ✅ **Adapted for Kylin Linux Advanced Server V10 (SP3) 2303 on aarch64 / Kunpeng-920**
> (kernel `4.19.90`, glibc `2.28-88`, GCC `7.3.0`). Our artifacts target **glibc ≥ 2.17**, below Kylin's 2.28, so they run as-is.
> For a binary that exactly matches the target's glibc/OpenSSL/systemd (especially with TLS), use `build-native.sh` on the Kylin host.

### Redis versions

| Version | License | x86_64 | aarch64 | Note |
|---|---|---|---|---|
| **8.12.2** | **RSALv2 / SSPLv1 / AGPLv3** | **✅ default** | **✅ default** | **Latest** (2026-12-08, security release); core-only |
| 8.10.5 / 8.8.6 / 8.6.10 / 8.4.10 / 8.2.13 | tri-license | ✅ | ✅ | 8.x line prior to 8.12; core-only (all 2026-12-08 security releases) |
| 8.0.6 | RSALv2 / SSPLv1 / AGPLv3 | ✅ | ✅ | core-only build |
| 7.4.12 | RSALv2 / SSPLv1 | ✅ | ✅ | Source-available licensing (2026-10-26 security release) |
| **7.2.17** | **BSD-3-Clause** | ✅ | ✅ | **Last BSD release**; default of the `7.x` branch |
| 6.2.24 / 7.0.15 | BSD-3-Clause | ✅ | ✅ | Requires GCC ≥ 5.1 |
| 5.0.14 | BSD-3-Clause | ✅ | ✅ | Builds even with stock GCC 4.8 |

- **✅** = the toolchain (GCC 10.2) satisfies requirements; artifacts require `glibc ≥ 2.17`.
- **core-only**: since Redis 8.10 the upstream source tarball bundles the module sources (RediSearch, JSON,
  TimeSeries, Bloom, vector-sets), so a bare `make` tries to build them — requiring **LLVM 21 + Rust 1.94 +
  CMake 3.25–3.31.6**, which a glibc 2.17 toolchain cannot provide. The 8.x line therefore pins
  `make build redis` (core only): KV, persistence (RDB/AOF), replication, Cluster, Sentinel, TLS, scripting.
  Need JSON/Search? Build those modules yourself on a newer-glibc host (e.g. Kylin V10 SP3) and load them separately.
- **Redis 8.12 build-system change**: the top-level `install` target became an alias for `deploy`
  (`scripts/deploy.sh`) and by default also builds/installs every bundled module; core also gained a
  `deps/croaring` dependency. This project adapts: core is built with `make build redis` and installed with
  `make install redis SKIP_BUILD=1 PREFIX=…` (8.12+ only; 8.10.x and earlier still use `make install PREFIX=…`).
- **Security updates (2026-12-08)**: 8.12.2 / 8.10.5 / 8.8.6 / 8.6.10 / 8.4.10 / 8.2.13 fix an ACL bypass
  (commands queued in `MULTI`/`EXEC` or woken blocked clients still ran as the `default` user after the
  client's user was deleted or its auth revoked). **8.12.2 additionally fixes**: a Lua debugger (`SCRIPT DEBUG`)
  cross-ACL use-after-free, a **Sentinel config-injection (unquoted runid/address from hello messages written
  to `sentinel.conf`, potentially RCE)**, and a Vector Sets crash. The Sentinel fix is in 8.12 only — projects
  running Sentinel should move to 8.12.2. The 2026-12-04 HIGH releases (8.10.4 / 8.8.5 / 8.6.9 / 8.4.9 /
  8.2.12) fixed a TLS handshake hang beyond 1024 connections, an unreadable listpack length, and a
  `ZRANGESTORE` use-after-free; when upgrading the 8.10 line go straight to 8.10.5.
- **Security updates (2026-10-26)**: 8.10.3 / 8.8.4 / 8.6.8 / 8.4.8 / 8.2.11 / 7.4.12 / 7.2.17 fix a heap
  buffer overflow when propagating a `PUBLISH`/`SPUBLISH` message larger than 4GB over the cluster bus.
  8.10.2 additionally fixed ACL revocation not applying to commands already queued in a transaction, and
  added `cluster-bus-port-protected-mode` (default `no`).
- Upstream dropped CentOS/RHEL 7 from its test matrix at 8.x. Validate 8.12.2 on a small scale first.
  Retry with `--build-arg DEVTOOLSET=devtoolset-12` (GCC 12.2) if you hit compiler errors.

### Licensing

| Versions | License | OSI-approved |
|---|---|---|
| 7.2.x and earlier | BSD-3-Clause | ✅ yes |
| 7.4.x – 7.8.x | RSALv2 **or** SSPLv1 (pick one) | ❌ no |
| **8.0.x and later** | RSALv2 / SSPLv1 **/ AGPLv3 — pick one; the *user* chooses** | ⚠️ AGPLv3 only |

| Your role | Impact |
|---|---|
| Self-hosted / internal infrastructure (most common) | **Effectively none** — all three permit internal use; the restrictions target selling Redis *as a managed service*. Pick AGPLv3 for the least friction. |
| Redistributing these binaries (what this project does) | All three permit it, but you **must ship the license text and keep notices**. This project bundles `LICENSE.redis.txt` automatically. |
| Modifying Redis and serving it over a network (SaaS / cloud) | AGPLv3 → publish your modified source; SSPLv1 → publish the whole service stack; RSALv2 → not copyleft, but you may not offer Redis functionality as a managed service to third parties. |
| Embedding in a closed-source product you sell | AGPLv3 / SSPLv1 copyleft reaches into your product; RSALv2 is looser but bars commercializing the software itself. |
| Corporate policy forbids AGPL / mandates OSI | 8.x leaves only non-OSI options → stay on **7.2.17 (BSD)** or use Valkey (BSD-3-Clause). |

**Bottom line**: internal use → 8.12.2 is fine; redistribution → ship the license text (handled here);
managed service or closed-source embedding → don't rely on the standard 8.x licenses, stay on
**7.2.17 (BSD)** or buy a commercial license.

## Quick start

### Option 1: Cloud CI (recommended)

- **GitHub Actions** — pushes to `main` build x86_64 + aarch64 and publish to the `latest` release. **Run workflow** lets you pick version / allocator / arch / TLS.
  > ⚠️ Binaries **must** be built inside this repo's Dockerfile — compiling on a plain Ubuntu runner links glibc 2.35+ and won't run on CentOS 7.6. aarch64 uses the free native `ubuntu-24.04-arm` runner (switch back to `ubuntu-latest` + `qemu: "true"` for private repos).
- **CNB (cnb.cool)** — pushes to `main`/`master` build **both** x86_64 and aarch64 on native nodes (`cnb:arch:amd64` / `cnb:arch:arm64:v8`) and publish to `latest`.

### Option 2: One-click offline install

Each tarball is self-contained (`install.sh` + `deploy-sentinel.sh` + `redis.service` + `redis.conf` + `LICENSE` + `LICENSE.redis.txt` inside):

```bash
tar xzf redis-8.12.2-aarch64.tar.gz
cd redis-8.12.2-aarch64
sudo ./install.sh          # install, or in-place update (auto version compare)
./install.sh --check       # dry run: show what would happen
```

### Option 3: Local Docker build

```bash
./build.sh image                 # build builder image for host arch
./build.sh image aarch64         # build aarch64 builder image (auto-registers QEMU)
./build.sh build                 # build default version (8.12.2)
./build.sh build 8.12.2 aarch64  # version + arch
./build.sh all 8.12.2            # both arches
```

Raw `docker` equivalent:

```bash
docker build -t redis-builder:el7 .
docker run --rm -v "$PWD/dist:/opt/dist" redis-builder:el7 \
  --redis-version 8.12.2 --malloc auto --smoke yes --output /opt/dist
```

### Option 4: Native build on the target host (Kylin / offline)

```bash
./build-native.sh                    # auto-detects OS / glibc / gcc / page size
./build-native.sh 8.12.2 jemalloc yes # version / allocator / TLS
./build-native.sh --install-deps      # let it install build deps via yum/dnf/apt
```

Native builds link the host's own OpenSSL/systemd and are the safest path for TLS.

## Build parameters

| Flag | Env var | Default | Description |
|---|---|---|---|
| `--redis-version` | `REDIS_VERSION` | `8.12.2` | Redis version |
| `--prefix` | `REDIS_PREFIX` | `/usr/local` | `make install PREFIX=` |
| `--output` | `OUTPUT_DIR` | `/opt/dist` | Artifact output dir |
| `--malloc` | `REDIS_MALLOC` | `auto` | `auto` \| `jemalloc` \| `libc` |
| `--tls` | `REDIS_TLS` | `no` | Build TLS support (Redis ≥ 6.0) |
| `--systemd` | `REDIS_SYSTEMD` | `no` | Build systemd support |
| `--modules` | `REDIS_MODULES` | `no` | Only for 8.0–8.8; **`yes` on 8.10+ fails fast** (bundled modules need LLVM 21 + Rust 1.94 + CMake, impossible on glibc 2.17) |
| `--lg-page` | `REDIS_LG_PAGE` | `16` on aarch64, `12` on x86_64 | jemalloc max page size (log2) |
| `--smoke` | `REDIS_SMOKE` | `yes` | Run a PING/PONG smoke test |

## ARM64 / Kylin notes

1. **Page size** — 64KB-page ARM64 kernels break jemalloc built for 4KB. Check with `getconf PAGESIZE`.
   This project passes `JEMALLOC_CONFIGURE_OPTS="--with-lg-page=16"` on aarch64 (Redis ≥ 7.0), which
   supports both 4KB and 64KB. For Redis < 7.0 on aarch64 it falls back to `libc`. Use `--malloc libc` to opt out entirely.
2. **TLS on aarch64** — the EL7 container links OpenSSL 1.0.2k (`libssl.so.10`), while Kylin/UOS ship OpenSSL 1.1.1
   (`libssl.so.1.1`). TLS builds from the container will fail to start on those hosts. TLS is **off by default** for
   aarch64; use `build-native.sh --tls yes` on the target host instead.
3. **Kunpeng 920** — optional `CFLAGS="-march=armv8-a+crc"` if you want explicit hardware-CRC usage.
4. **`ARM64-COW-BUG` on startup** — if `transparent_hugepage/enabled` is `always`, Redis refuses to
   start on aarch64 to avoid data corruption. Set THP to `madvise`/`never`, or add
   `ignore-warnings ARM64-COW-BUG` to `redis.conf`. The smoke test passes that flag automatically
   on aarch64 so builds don't fail on this host-level condition.

## Release semantics

> This is the **`main`** branch (8.x line): its rolling release tag is **`latest`**.
> The `7.x` branch uses `latest-7.x`.

| Trigger | Builds | Release |
|---|---|---|
| push to `main` / `master` | default version 8.12.2 (both arches) | `latest` (rolling) **+ `vRedis-8.12.2` (per version)** |
| tag `vRedis-x.y.z` | that version only | tag-named release (frozen) |
| manual dispatch | any version/allocator/arch | `vRedis-{version}` |

Every build also lands in a **version-specific release** (`vRedis-x.y.z`), so 8.12.2 and 7.2.17
each keep their own tag and assets; the rolling `latest` only carries the current default version.

## Production Sentinel topology (multi-host)

`deploy-sentinel.sh` runs six instances on one box (separated by port) to prove that *this binary*
replicates, elects and fails over correctly. It is **not** a production topology: three sentinels on
one machine share a kernel, a NIC and a power supply, so a host failure takes all of them down and
quorum buys you nothing.

**Lazy mode — one command per role.** `deploy-node.sh` generates `redis.conf` / `sentinel.conf` /
systemd units from the current environment (memory → `maxmemory`, cores → `io-threads`, detected IP →
`replica-announce-ip`, plus THP / `overcommit_memory` / fd-limit checks). Only role + password + port
are required:

```bash
# on host A (master)
sudo ./deploy-node.sh master --password 'YourPass' --port 6379
#   it prints the exact commands for the other hosts, IP already filled in

# on hosts B and C (replicas)
sudo ./deploy-node.sh replica --master-host <A-ip> --password 'YourPass'

# on A, B and C (sentinels)
sudo ./deploy-node.sh sentinel --master-host <A-ip> --password 'YourPass' --quorum 2

# day-2 operations
sudo ./deploy-node.sh status
sudo ./deploy-node.sh uninstall [--purge]
```

Single-box test layouts must declare themselves with `--single-host` (or the `single` subcommand) so
memory is split across instances and ports avoid 6379/26379. `--password` is mandatory: sentinels carry
it too, otherwise `protected-mode` rejects the sentinels' own non-loopback peer connections and quorum
can never be reached.

**Recommended: three machines, each running 1 Redis + 1 Sentinel** (or 3 data hosts + 3 separate
sentinel hosts). Use an odd number of sentinels, quorum = majority:

```conf
# redis.conf on node-a (master)
bind 10.0.0.11
requirepass <pass>
masterauth <pass>          # required: after a failover the old master is demoted to replica

# redis.conf on node-b / node-c (replicas)
replicaof 10.0.0.11 6379

# sentinel.conf on all three (identical except port/paths)
sentinel monitor mymaster 10.0.0.11 6379 2
sentinel auth-pass mymaster <pass>
sentinel down-after-milliseconds mymaster 5000
sentinel failover-timeout mymaster 60000
sentinel parallel-syncs mymaster 1
```

Notes that bite in practice:

- The address in `sentinel monitor` must be reachable **from every other sentinel**; behind NAT or
  containers declare the public address with `sentinel announce-ip` / `sentinel announce-port`.
- Sentinels **rewrite their own config file** (epochs, known sentinels/replicas): keep the file
  writable and don't let a config-management tool overwrite it on every run.
- Clients must not hard-code the master IP — use a Sentinel-aware client
  (`SENTINEL get-master-addr-by-name`) or a VIP/HAProxy in front.

**Step-by-step (node-a master, node-b/node-c replicas, one sentinel per host):**

```bash
# 1) every host: unpack the release tarball and install the binaries
tar xzf redis-8.12.2-x86_64.tar.gz && cd redis-8.12.2-x86_64
sudo ./install.sh                    # binaries + /etc/redis/redis.conf + unit; does NOT start it

# 2) node-a: set bind/requirepass/masterauth/replica-announce-ip in /etc/redis/redis.conf
sudo systemctl start redis && redis-cli -a '<pass>' ping

# 3) node-b / node-c: same settings, plus
echo 'replicaof 10.0.0.11 6379' | sudo tee -a /etc/redis/redis.conf
sudo systemctl start redis
redis-cli -a '<pass>' info replication | grep -E 'role|master_link_status'   # role:slave, up

# 4) all three: sentinel.conf (see above), then a unit (not shipped in the tarball)
sudo tee /etc/systemd/system/redis-sentinel.service >/dev/null <<'EOF'
[Unit]
Description=Redis Sentinel
After=network.target
[Service]
Type=simple
User=redis
Group=redis
ExecStart=/usr/local/bin/redis-server /etc/redis/sentinel.conf --sentinel
Restart=always
LimitNOFILE=10032
[Install]
WantedBy=multi-user.target
EOF
sudo chown redis:redis /etc/redis/sentinel.conf
sudo systemctl daemon-reload && sudo systemctl enable --now redis-sentinel

# 5) verify from any sentinel
redis-cli -p 26379 sentinel master mymaster       # num-slaves 2, flags master
redis-cli -p 26379 sentinel sentinels mymaster    # the other two sentinels

# 6) failover drill: stop the master, watch the new one appear, then bring the old one back as replica
sudo systemctl stop redis                          # on node-a
redis-cli -p 26379 sentinel get-master-addr-by-name mymaster
sudo systemctl start redis                         # node-a rejoins as replica
```

Allow 6379 between data nodes, and 26379 between sentinels and from clients. Never expose either
port to the public internet — whoever can reach a sentinel can rewrite your topology.

The script cannot emulate cross-host partitions, clock skew or whole-machine loss; those must be
tested on the real multi-host layout.

## Upgrade procedure

> ⚠️ **Redis has no `kill -USR2`-style hot binary upgrade.** Replacing the binary requires restarting the
> process. Always back up `dump.rdb` / `appendonlydir/` and `redis.conf` first.

**Step 0 — validate config compatibility across major versions.** Redis 7 renamed the `*-ziplist-*`
directives to `*-listpack-*`; old names make the new process fail to start. Since Redis has no
`nginx -t`, validate by starting a temporary instance on a spare port and reading its log.

Then: **standalone** → stop, swap binaries, start. **Replica/Sentinel/Cluster** → roll replicas first,
then fail over and upgrade the former primaries one node at a time.

**Downgrade caveat:** Redis 7.x uses multi-part AOF (`appendonlydir/`). Rolling back to 6.x requires
disabling AOF / restoring from RDB first.

## Smoke tests

Every build automatically runs: `redis-server --version`, max `GLIBC_*` symbol version (`objdump -T`),
`ldd`, and a **real instance start + `PING` → `PONG`**. Results land in `BUILD-INFO.txt` inside the artifact directory.

## License

[MIT](LICENSE) © JackCh3n

> This repository contains build scripts only — **no Redis source code**. Built artifacts are subject to
> the license of the corresponding Redis version.
