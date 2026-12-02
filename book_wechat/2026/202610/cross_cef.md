---
title: 在信创项目中交叉编译 CEF
cover: ./images/cross_cef_title.png
---

# 在信创项目中交叉编译 CEF

在上一篇文章《[交叉编译信创系统浏览器](https://mp.weixin.qq.com/s/WqmCPT1XiEThpXvze3kbuw)》中，我介绍了如何为信创系统构建 Chromium 浏览器。

不过，并不是所有项目都需要一个完整的浏览器。开发通用浏览器不仅需要投入大量人力维护 Chromium 内核，还需要持续跟进上游版本、修复安全漏洞，并围绕用户需求开发各种功能。对于大多数项目而言，这样做的成本太高，并不划算。

况且在信创领域，360、奇安信、龙芯等厂商也已经推出了各自的浏览器产品，竞争相当激烈。相比之下，更多项目的实际需求是将浏览器能力集成到现有产品中。例如，基于 B/S 架构的 OA、HIS 等业务系统，或者需要内嵌网页界面的桌面应用，都可能需要在自己的产品中集成浏览器内核。

这类需求并不一定需要开发一个完整的浏览器。基于 **CEF（Chromium Embedded Framework）**，可以将 Chromium 的网页渲染、JavaScript 执行等能力嵌入到现有应用中，由应用自身负责窗口管理、业务交互和界面设计，是一个得到很多开发者认可的方案。

本文以 Chromium 126.0.6478.182 为例，介绍如何在信创项目中准备 Chromium 源码、获取对应版本的 CEF，并在 deepin v25 x86_64 环境下交叉编译 ARM64 版 CEF，最后生成可以对外分发的 CEF 二进制包。

## 一、下载 Chromium 源码

首先，前往 [chromium-full-src-tarballs](https://github.com/mogoweb/chromium-full-src-tarballs) 下载完整的 Chromium 源码包，选择与目标版本和 CPU 架构对应的压缩包。

本文以 **Chromium 126.0.6478.182 Linux ARM64 完整源码包**为例。按照该项目的说明下载并解压后，目录结构如下：

```text
chromium-full-src-126.0.6478.182-linux-arm64/
├── chromium-build-manifest.txt
├── depot_tools/
└── src/
```

后文使用环境变量 `$CHROMIUM_FULL_SRC` 表示解压后的源码包根目录。

例如：

```bash
export CHROMIUM_FULL_SRC=/path/to/chromium-full-src-126.0.6478.182-linux-arm64
```

请根据实际解压位置修改路径。

需要注意的是，为了减小压缩包体积，该项目的完整源码包不包含 Chromium 源码树原有的 git 元数据。但在后续应用 CEF 补丁时，会用到 `git apply` 等 git 命令，可以在 Chromium 源码目录下初始化一个临时 git 仓库：

```bash
cd "$CHROMIUM_FULL_SRC/src"

git init
git add .
```

## 二、下载对应版本的 CEF

Chromium 的版本迭代非常快，而且上游并不承诺其内部代码接口在不同大版本之间保持兼容。CEF 需要跟随 Chromium 的版本变化，持续适配相关代码，并提供相对稳定的嵌入式浏览器接口。

因此，使用 CEF 时，首先要确定 Chromium 的版本，再选择与之对应的 CEF 分支。**Chromium 与 CEF 的版本必须匹配，不能随意混用。**

CEF 官方文档提供了分支与构建说明，可以前往以下页面查询：

[CEF Branches and Building](https://chromiumembedded.github.io/cef/branches_and_building)

![](./images/cross_cef_01.png)

CEF 根据 Chromium 版本及维护策略，对分支进行了不同的维护周期划分。官方文档中的 Stable、Extended 和 LTC/LTS 等渠道，分别对应不同的版本发布和安全维护策略。

对于已经发布、但不再处于当前维护周期的 Chromium 版本，还可以在 Legacy Release Branches 中查找对应的 CEF 分支。

本文使用的 Chromium 版本为 `126.0.6478.182`，对应的 Chromium 分支编号是 `6478`。根据 CEF 的分支对应关系，选择 CEF 的 `6478` 分支。

![](./images/cross_cef_02.png)

接下来，获取 CEF 源码：

```bash
git clone https://github.com/chromiumembedded/cef.git
cd cef

git switch -c 6478 --track origin/6478

cd ..
```

这里创建本地 `6478` 分支，并跟踪远程的 `origin/6478` 分支。

随后，将 `cef` 目录移动到 Chromium 源码目录下：

```bash
mv cef "$CHROMIUM_FULL_SRC/src/"
```

完成后，CEF 源码位于：

```text
$CHROMIUM_FULL_SRC/src/cef
```

至此，Chromium 和 CEF 的源码已经准备完成。接下来需要应用 CEF 补丁，并生成对应的构建工程。

## 三、交叉编译 CEF

### 1. 配置构建环境

首先，将 `depot_tools` 添加到 `PATH`，并关闭其自动更新功能：

```bash
export PATH="$CHROMIUM_FULL_SRC/depot_tools:$PATH"
export DEPOT_TOOLS_UPDATE=0
```

`depot_tools` 是 Chromium 项目的构建工具集合，其中包含 `gclient`、`gn`、`autoninja` 等工具。

### 2. 应用 CEF 补丁并生成构建工程

在 Chromium 源码目录下执行：

```bash
cd "$CHROMIUM_FULL_SRC/src"

GN_DEFINES="use_sysroot=true target_cpu=arm64 cef_use_gtk=true" \
GN_OUT_CONFIGS=Release_GN_arm64 \
python3 cef/tools/gclient_hook.py
```

这一步会执行 CEF 的构建准备流程，包括应用相应的 CEF 补丁，并根据指定的 GN 配置准备构建工程。

其中，几个关键参数的含义如下：

- `use_sysroot=true`：启用 sysroot，使用目标平台对应的系统头文件和库。
- `target_cpu=arm64`：将目标 CPU 架构指定为 ARM64。
- `cef_use_gtk=true`：启用 CEF 的 GTK 支持。
- `GN_OUT_CONFIGS=Release_GN_arm64`：指定生成的 GN 构建输出目录名称。

在项目中，可能还会根据需要，启用其它的参数，请参考 Chromium 文档。

### 3. 编译 CEF

完成构建准备后，执行以下命令：

```bash
autoninja -C out/Release_GN_arm64 cefclient chrome_sandbox
```

如果构建成功，可以在对应的输出目录 `out/Release_GN_arm64` 中找到生成的目标文件。

## 四、生成 CEF 二进制分发包

CEF 不仅提供源码，也提供编译好的二进制分发包。开发者可以直接从官方构建站点下载：

[CEF Builds](https://cef-builds.spotifycdn.com)

官方站点提供了不同平台、架构和版本的预编译包，可以用于快速集成和验证。

![](./images/cross_cef_03.png)

我们也可以在完成源码编译后，使用 CEF 提供的分发脚本生成自己的二进制包。

出于构建一次得几个小时考虑，一般只编译 Release 版本，所以只能分发 minimal 包，使用以下命令：

```bash
cd "$CHROMIUM_FULL_SRC/src/cef/tools"

./make_distrib.sh --ninja-build --arm64-build --minimal
```

生成的文件位于 `$CHROMIUM_FULL_SRC/src/cef/binary_distrib` 下。

## 五、小结

对于信创项目而言，并不是所有场景都需要从零开始开发一款完整的浏览器。对于需要网页渲染能力的桌面软件或业务系统，CEF 提供了一种将 Chromium 内核集成到现有产品中的方案。

本文以 Chromium 126.0.6478.182 为例，介绍了 CEF 的基本构建流程：

1. 下载对应架构的 Chromium 完整源码包。
2. 获取与 Chromium 版本匹配的 CEF 分支。
3. 应用 CEF 补丁并生成 GN 构建工程。
4. 编译 CEF 相关目标。
5. 使用分发脚本生成 CEF 二进制包。

对于希望在国产 Linux 系统上集成网页渲染能力的项目，CEF 是一个值得考虑的技术方案。

希望本文对大家有所帮助，如果大家有什么浏览器、CEF 等方面的问题，欢迎交流！
