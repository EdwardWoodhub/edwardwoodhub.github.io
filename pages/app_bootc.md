---
title: bootc的演化
full_width: true
---

我们的讨论从 SteamOS 的更新机制切入，逐步展开到了整个不可变 Linux 生态的架构差异、工程痛点与未来格局：

### 1. 主流不可变系统的底层更新机制

* **SteamOS（`RAUC` + `desync`）：** 采用“网络按数据块（Chunk）增量拉取，本地 A/B 双分区完整重建”的混合模式，兼顾省流量与原子回滚。
* **Elemental（OCI + Btrfs / `.img`）：** 仅将 OCI 仓库当作分发渠道，更新时流式解压落盘且不保留本地 OCI 层缓存，因此原生 `elemental upgrade` 每次都是全量下载。
* **`bootc`（OCI + OSTree）：** 与 `Containerfile` 同源，本地 OSTree 内容寻址仓库原生追踪 OCI 层哈希，未变动层直接跳过，是真正打通“构建—分发—增量更新”闭环的方案。
* **NixOS（`/nix/store` + SQLite）：** 自身基于 DAG 依赖图和二进制缓存实现单包级增量；硬塞进线性 OCI 镜像会造成架构错配，既要全量拉取又要本地注册数据库。
* **systemd 阵营（`mkosi` + `systemd-sysupdate` + `dm-verity`）：** 配置声明式、构建命令式，依赖静态 HTTP 分发，安全防篡改（UKI + TPM2 + 块级校验）做到极致，但网络更新默认全量且物理 A/B 分区占空间。
* **Debian：** 保持“坐等标准收敛”的策略，不急于押注单一商业方案，而是作为稳固的底层积木供社区自由组装。

### 2. Elemental 增量更新的症结与曲线方案

* **构建侧问题：** 你当前的 `Containerfile` 将带时间戳的 `ENV VERSION` 置于顶部、将内核底座与常用工具混在同一个 `zypper install` 层，且 `build.yml` 未配置 Buildx 远程缓存，导致每次构建所有层哈希都会失效。


* **客户端解法：** 即使修好构建分层，Elemental 原生仍会全量拉取。唯一的曲线方案是利用系统预装的 `podman` 先执行 `podman pull` 充当本地 OCI 层缓存，挂载后再通过 `elemental upgrade --system dir:` 落盘，代价是本地持久化分区需常驻一份完整镜像副本。

### 3. `bootc` 在 openSUSE 和 NixOS 上落地困难的原因

* **openSUSE：** 官方已有 MicroOS（Btrfs + Snapper）和 Elemental 竞品，缺乏适配动力；稳定源中 `bootc`/`ostree`/`bootupd` 打包缺位，且 Btrfs 快照引导与 `bootc` 存在冲突。
* **NixOS：** 非 FHS 架构与 OSTree 严格的 `usr-merge` 洁癖根本冲突；保留 `/nix/store` 失去 OCI 增量意义，强行 FHS 化剥离 `/nix/store` 则需重写启动链和路径依赖。
* **`bootc` 自身包袱：** 现阶段仍强绑定红帽系的 OSTree 中间层、`dracut` 约定与 `bootupctl`/GRUB2 引导脚本，迫使非红帽系统必须编写大量胶水代码。

### 4. 未来演进与大厂博弈（红帽 vs. 微软）

* **下一代 `bootc`（1–2 年内成熟）：** 上游正通过 **原生 `composefs`（去 OSTree 化）+ 标准 UKI（去 GRUB 胶水化）** 进行自我革命。虽然 Elemental 和 NixOS 官方不会归顺，但社区和个人自建玩家很快就能以极低胶水成本将 Debian、openSUSE 或 Nix 产物接入新版 `bootc`。
* **生态博弈：** 微软（Azure Linux、WSL 官方支持 Fedora、挖走 systemd 之父 Lennart）与红帽在商业上互补、在底层话语权上互卷。最终格局大概率是：**微软/systemd 阵营赢得底层安全规范（UKI、TPM2、`dm-verity`）并守住高安全垂直场景，而红帽的新版 `bootc` 凭借 OCI 容器惯性与吸纳 UKI/`composefs`，吃下通用不可变 Linux 的分发入口与开发者心智。**

### 补充

[Relationship with other projects - bootc](https://bootc.dev/bootc/bootc-relationships.7.html)

