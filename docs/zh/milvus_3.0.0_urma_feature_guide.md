# Milvus 3.0.0鲲鹏URMA超节点全局分布式图检索 特性指南

本文档介绍Milvus 3.0.0鲲鹏URMA超节点全局分布式图检索特性。通过在开源Milvus 3.0.0源码中应用配套优化补丁并集成全局HNSW算法，实现跨查询节点的全局图数据访问和协同检索。本文说明特性原理、源码获取、补丁应用、编译方法及VectorDBBench测试方式。

## 特性描述

### 简介

传统分布式向量检索通常将向量划分到不同Segment或节点，在各自索引中检索后合并结果。全局分布式HNSW图则以逻辑统一的图组织向量与邻接关系，图数据按Shard分布于多个QueryNode。搜索可以沿跨Shard的图边访问远端数据，减少独立索引边界对全局图遍历的限制。

本特性面向具备URMA能力的鲲鹏服务器，在Milvus中接入URMA资源管理、远端节点发现和通信机制，并结合全局HNSW算法完成分布式图检索。

### 原理描述

- **全局图组织**：全局HNSW维护逻辑统一的图节点ID、入口和邻接关系。查询由入口开始扩展候选节点，遍历过程可以跨越图数据所在的Shard。
- **跨节点通信**：QueryNode初始化URMA资源、创建本地Jetty，通过etcd发布节点信息，并利用Snapshot/Watch发现远端节点和维护连接。
- **协同检索**：查询由Milvus Proxy进入QueryNode。对于远端图节点，可通过URMA READ获取必要数据；在支持距离下推的版本中，也可借助Mailbox、WRITE_NOTIFY等机制由远端节点参与距离计算，最终返回TopK结果。

```text
客户端 / VectorDBBench
        │
        ▼
   Milvus Proxy
        │
        ▼
     QueryNode ── 全局HNSW搜索状态
        │
   ┌────┴──────────┐
   ▼               ▼
本地Shard       远端Shard
   │               │
本地访问       URMA READ / 距离下推
   └──────┬────────┘
          ▼
       返回TopK
```

### 应用场景

适用于鲲鹏超节点环境中的大规模向量相似度检索、语义检索及知识库检索等应用。

本次需求主要交付**全局索引算法优化**。对接Milvus实际上是作为载具，向客户呈现算法优化后的性能效果。鉴于客户实际使用的数据库为自研数据库（非Milvus），测试聚焦于**算法优化测试**，因此对功能及可靠性测试场景作如下约束。

**测试场景约束如下：**

| 序号 | 测试场景 | 算法约束 | Milvus功能约束 |
|---|---|---|---|
| 1 | 一次只能构建一个索引，构建过程中重启会导致构建失败，再次构建索引需重置整个集群 | 算法框架当前为单例模式，不支持多Collection | 不支持数据重复导入的场景 |
| 2 | DataNode故障一段时间，不具备自动化恢复能力，不具备断点续传能力，但提供运维恢复的手段 | 不涉及 | DataNode容灾能力需由Milvus业务提供多副本完成 |
| 3 | 不支持QN节点1→N→1扩缩容与并发注册注销 | 不支持动态增量索引插入 | 不支持QN节点1→N→1扩缩容与并发注册注销 |
| 4 | 不支持重复数据导入，不支持不同业务场景数据的混合存储 | 不支持动态增量索引插入，不支持多Collection | 不支持不同数据的导入 |
| 5 | 多副本场景下，QN节点依次故障不能保障业务的连续性 | 不涉及 | 由Milvus业务控制重试以及多副本构建 |
| 6 | 不支持etcd leader切换以及全挂恢复，恢复后需要客户自行完成QN节点的注册 | 不涉及 | 由Milvus业务控制重试以及多副本构建 |

> **说明：** 上述约束仅针对本特性交付的算法优化范围，不代表Milvus作为数据库产品的完整功能与可靠性能力；相关容灾、重试与多副本能力由Milvus业务侧或客户自研数据库承接。

## 已验证环境

本文以鲲鹏Aarch64与openEuler 24.03 LTS SP3环境为参考。具体硬件、URMA驱动和依赖版本应与实际运行环境相匹配。

**表1 硬件要求**

| 项目 | 要求 |
|---|---|
| 处理器 | 鲲鹏950处理器 |
| URMA | 具备可用的URMA设备、驱动与远端通信能力 |
| 网络 | 参与检索的服务器之间URMA网络互通 |

**表2 软件要求**

| 项目 | 版本或要求 | 获取地址 |
|---|---|---|
| 操作系统 | openEuler 24.03 LTS SP3（AArch64） | [openEuler下载地址](https://repo.huaweicloud.com/openeuler/openEuler-24.03-LTS-SP3/ISO/aarch64/openEuler-24.03-LTS-SP3-everything-aarch64-dvd.iso) |
| Milvus | 官方源码`v3.0.0` | [Milvus v3.0.0](https://github.com/milvus-io/milvus/releases/tag/v3.0.0) |
| URMA运行依赖 | 与操作系统、驱动匹配的UMDK-URMA及libummu等 | [openEuler软件包仓库](https://repo.openeuler.org/openEuler-24.03-LTS-SP3/update/aarch64/) |
| Milvus URMA补丁 | `0001-milvus-add-urma-global-hnsw-search.patch` | [补丁获取地址](https://gitcode.com/boostkit/milvus/blob/master/src/milvus-3.0.0/feature-patches/0001-milvus-add-urma-global-hnsw-search.patch) |
| 全局HNSW算法 | 与Milvus URMA补丁匹配的`gd-hnsw`版本 | [gd-hnsw源码仓库](https://gitcode.com/boostkit/gd-hnsw) |
| 编译工具 | Go、CMake、Conan、Rust及Milvus依赖 | [Milvus v3.0.0编译说明](https://github.com/milvus-io/milvus/blob/v3.0.0/DEVELOPMENT.md) |
| 测试工具 | VectorDBBench及本特性配套适配 | [VectorDBBench源码](https://github.com/zilliztech/VectorDBBench) |

## 安装和使用特性

本特性以补丁形式接入Milvus 3.0.0。**补丁必须与官方`v3.0.0`源码基线匹配**；如果补丁基于其他研发分支生成，应先完成适配，不能直接假定能够应用到官方版本。全局HNSW算法若以独立仓库或补丁提供，还需按照对应版本的集成说明接入Milvus构建系统。

1. 获取官方Milvus 3.0.0源码。

   在鲲鹏ARM64编译服务器执行以下命令获取milvus源码。

   ```bash
   mkdir -p ~/milvus-urma
   cd ~/milvus-urma
   git clone --branch v3.0.0 --single-branch \
     https://github.com/milvus-io/milvus.git milvus
   cd milvus
   git describe --tags --exact-match
   git rev-parse HEAD
   ```

   `git describe`应输出`v3.0.0`。该版本对应Milvus官方发布源码，不使用改造版CI仓库。

2. 获取并应用优化补丁。

   从[BoostKit Milvus仓库](https://gitcode.com/boostkit/milvus/blob/master/src/milvus-3.0.0/feature-patches/0001-milvus-add-urma-global-hnsw-search.patch)获取`0001-milvus-add-urma-global-hnsw-search.patch`。以下命令以补丁已发布在`src/milvus-3.0.0/feature-patches`目录、并适配官方`v3.0.0`为前提。

   ```bash
   cd ~/milvus-urma
   git clone --branch master --depth 1 \
     https://gitcode.com/boostkit/milvus.git boostkit-milvus

   cd ~/milvus-urma/milvus
   PATCH_FILE=~/milvus-urma/boostkit-milvus/0001-milvus-add-urma-global-hnsw-search.patch
   test -s "$PATCH_FILE"
   git apply --check "$PATCH_FILE"
   git apply "$PATCH_FILE"
   git diff --check
   git status --short
   ```

   `git apply --check`用于确认补丁可应用到当前源码。若检查失败，应先核对官方`v3.0.0`基线、补丁文件和重复应用情况；不能跳过检查强行应用。上述发布位置和适配关系在正式发布前需完成实测确认。

3. 获取并集成全局分布式HNSW算法。

   全局分布式HNSW算法由独立的[gd-hnsw源码仓库](https://gitcode.com/boostkit/gd-hnsw)提供。应用Milvus URMA优化补丁后，需要使用算法仓库中`gd_hnsw_urma`子目录下的源码替换Milvus源码目录`internal/core/thirdparty/ub_hnsw`下的原有算法代码。

   1. 获取全局分布式HNSW算法源码。

      ```bash
      cd ~/milvus-urma

      git clone --branch master --single-branch \
        https://gitcode.com/boostkit/gd-hnsw.git gd-hnsw

      cd gd-hnsw
      git rev-parse HEAD
      ```

   2. 替换Milvus中的全局分布式HNSW算法代码。

      ```bash
      cd ~/milvus-urma/milvus

      # 仅替换ub_hnsw目录，不影响其他第三方依赖
      TARGET=internal/core/thirdparty/ub_hnsw
      SOURCE=~/milvus-urma/gd-hnsw/gd_hnsw_urma

      # 确认算法工程目录及构建文件存在
      ls -lh "$SOURCE/CMakeLists.txt"

      # 先检查将被替换的文件
      rsync -av --delete --dry-run --exclude='.git' \
        "$SOURCE/" "$TARGET/"

      # 确认后执行完整替换
      rsync -av --delete --exclude='.git' \
        "$SOURCE/" "$TARGET/"

      # 检查算法构建文件
      test -f "$TARGET/CMakeLists.txt"
      ```

   > **说明：** 算法源码位于`gd_hnsw_urma`子目录，需确保算法版本与Milvus URMA补丁匹配。执行同步前，请确认目标目录中无须保留的本地修改，避免旧文件残留或有效修改丢失。

4. 联合编译Milvus。

   完成Milvus URMA优化补丁应用和全局分布式HNSW算法源码替换后，按照[Milvus 3.0.0官方编译说明](https://github.com/milvus-io/milvus/blob/v3.0.0/DEVELOPMENT.md)安装相关编译依赖，在Milvus源码根目录执行联合编译。

   ```bash
   cd ~/milvus-urma/milvus

   ENABLE_URMA=ON make milvus

   ls -lh bin/milvus
   ls -lh internal/core/output/lib/libmilvus_core.so
   ```

   > **说明：** 本项目相关代码由华为开发并贡献至上游开源社区仓库。项目使用的安全编译脚本由开源社区提供和维护，非华为开发或维护。安全编译脚本的实现逻辑、编译规则及后续更新维护由开源社区负责。
   >
   > 用户在代码编译构建时，推荐启用安全编译选项（如栈保护、ASLR、RELRO、NX等）进行构建，以规避缓冲区溢出、代码注入等安全风险。默认构建脚本仅用于基础验证，不保证满足所有场景的安全合规要求。

   Milvus构建系统将编译集成在`internal/core/thirdparty/ub_hnsw`目录下的算法源码，并生成Milvus可执行程序及相关运行库。编译完成后，可按照“配置说明”开启URMA全局索引检索功能。

5. 使用VectorDBBench测试。

   采用公开GIST-960数据集，通过与本特性适配的VectorDBBench执行Collection创建、数据插入、HNSW索引构建、加载及Search操作。数据下载、HDF5转Parquet、VectorDBBench源码修改与执行脚本的完整步骤参见《Milvus数据库VectorDBBench测试指导（URMA全局图检索）》（公开地址待补充）。

   在完成测试工具准备并配置好Milvus连接地址后，执行：

   ```bash
   /opt/milvus-urma/run-vectordbbench.sh
   ```

   上述脚本由配套测试指导创建，重点关注QPS、查询时延和Recall。测试时还应结合服务端索引元数据或运行日志，确认全局图Shard加载及URMA跨节点访问已生效。
   
## 配置说明

本特性涉及Milvus运行配置和VectorDBBench索引、测试参数两部分。Milvus运行参数以应用URMA补丁后的`configs/milvus.yaml`为依据，可通过`user.yaml`覆盖；下表中的“当前配置值”取自所提供的改造版配置文件，不代表官方原生Milvus 3.0.0支持这些扩展项，也不代表适用于所有部署场景。

### 关键配置与使能关系

启用全局分布式HNSW检索需要区分编译、运行与索引创建三个阶段，三者不能互相替代。

| 配置阶段 | 配置项 | 用途及要求 |
|---|---|---|
| 编译阶段 | `ENABLE_URMA=ON` | 在应用URMA补丁并集成`gd-hnsw`源码后，编译URMA相关程序和运行库。 |
| 运行阶段 | `queryNode.urma.globalIndex.enabled: true` | 启用全局索引检索路径及配套URMA/UB运行时；还需要本地URMA资源和远端通信可用。 |
| 索引创建阶段 | `global_index_shard_count=32` | 由VectorDBBench通过索引创建请求传入，表示全局HNSW图的目标Shard数量；不是`milvus.yaml`字段。构建索引必须显式指定`global_index_shard_count`参数，用于设置全局HNSW索引的分片数量。 |

**关键参数的配置建议**如下：

| 参数 | 配置要求 | 说明 |
|---|---|---|
| `queryNode.urma.globalIndex.enabled` | 开启全局索引模式时设为`true` | 只编译URMA支持而不开启此选项，不能视为已使用全局检索路径。 |
| `queryNode.urma.device` | 按宿主机实际设备配置 | 空字符串会选择枚举到的首个设备；多设备环境建议显式指定。 |
| `queryNode.urma.transportMode` | 使用驱动支持的模式 | 所提供配置使用`rm`；原配置注释表明当前驱动不接受`rc`方式创建JFS。 |
| `queryNode.urma.globalIndex.builder` | 保持与补丁和算法版本一致 | 本次配置值为`faiss`，不要随意替换为未经验证的名称。 |
| `queryNode.ub.runtimeOptions` | 按配套版本设置 | 控制距离计算策略和请求缓冲等运行时行为；部分选项会覆盖独立设置。 |
| `queryNode.ub.threads.*` | 可先保持`0` | `0`由UB运行时自动计算线程数量。 |
| `queryNode.ub.cpuBindMode` | 可先保持`auto` | 按CPU拓扑执行绑定；具体效果与可用CPU集合及NUMA布局有关。 |

> **须知：** 配置值本身不构成全局检索生效的证明。需要结合索引元数据、QueryNode日志及URMA通信行为，确认全局图Shard已加载并发生跨节点访问。

**表3 URMA资源与全局索引配置参数**

| 参数名称 | 参数说明 | 当前配置值 |
|---|---|---|
| `queryNode.urma.device` | 本地URMA设备名称；留空时选择枚举到的第一个设备，应根据实际环境确认。 | `""` |
| `queryNode.urma.eidIdx` | 创建URMA Context时使用的EID索引。 | `0` |
| `queryNode.urma.uasid` | URMA地址空间标识；设为`0`时由UMDK分配。 | `0` |
| `queryNode.urma.failFast` | URMA资源初始化或远端Endpoint解析失败时，是否使QueryNode启动失败。 | `true` |
| `queryNode.urma.remoteNodes` | 可选的远端节点静态配置，格式为`nodeID|device|eidIndex|eid|uasid`，使用自动发现时是否需要设置以实际实现为准。 | `""` |
| `queryNode.urma.jfcDepth` | 本地完成队列JFC的深度，不应超过设备能力。 | `1024` |
| `queryNode.urma.jfsDepth` | 本地发送队列JFS的深度，不应超过设备能力。 | `1024` |
| `queryNode.urma.jfrDepth` | 本地接收队列JFR的深度，不应超过设备能力。 | `1024` |
| `queryNode.urma.transportMode` | URMA传输模式，支持`rm`（可靠消息）或`rc`（可靠连接）；当前配置注释说明现用驱动要求`rm`。 | `rm` |
| `queryNode.urma.globalIndex.enabled` | 是否启用全局分布式索引模式；`false`使用原生检索流程，`true`启用全局索引与URMA/UB运行时。 | `true` |
| `queryNode.urma.globalIndex.builder` | 全局索引构建后端的配置标识；当前文件设置为`faiss`，其他可选值及兼容性以所用补丁实现为准。 | `faiss` |

**表4 UB检索运行时配置参数**

| 参数名称 | 参数说明 | 当前配置值 |
|---|---|---|
| `queryNode.ub.runtimeOptions` | 全局索引检索运行时的选项字符串；当前包含距离计算下推、Dot/Norm相关优化、底层邻接排序策略及请求环深度配置。其选项串可能覆盖相应独立配置项。 | 见下方示例 |
| `queryNode.ub.threads.search` | 图搜索工作线程数；`0`表示自动确定。 | `0` |
| `queryNode.ub.threads.distance` | 距离计算工作线程数；`0`表示自动确定。 | `0` |
| `queryNode.ub.threads.readProgress` | URMA读操作进度处理线程数；`0`表示自动确定。 | `0` |
| `queryNode.ub.threads.rpcProgress` | RPC进度处理线程数；`0`表示自动确定。 | `0` |
| `queryNode.ub.cpuBindMode` | CPU绑定模式；`auto`按拓扑自动绑定，`none`不绑定。 | `auto` |
| `queryNode.ub.cpuLayout` | CPU布局策略，可选`contiguous`、`llc-isolated`、`llc-spread`。 | `contiguous` |
| `queryNode.ub.progressMode` | 进度处理策略；`busy`采用忙轮询，`adaptive`采用自适应等待。 | `busy` |
| `queryNode.ub.allowedCpusSource` | 可用CPU集合来源；支持`cgroup`、`yaml`、`numa`。 | `cgroup` |
| `queryNode.ub.allowedCpus` | 当`allowedCpusSource=yaml`时指定CPU列表。 | `"[]"` |
| `queryNode.ub.numaNode` | 当`allowedCpusSource=numa`时指定NUMA节点。 | `0` |
| `queryNode.ub.proxyShardRouting` | 将一次全局索引搜索请求的完整NQ批次路由至单个vchannel，避免按所有vchannel重复展开。 | `true` |
| `queryNode.ub.singleForwarder` | 每个Collection转发一次UB搜索请求，而不是每个vchannel分别转发。 | `true` |

当前`queryNode.ub.runtimeOptions`的配置为：

```yaml
queryNode:
  ub:
    runtimeOptions: "--distance-policy pushdown --use-dot-norm --layer0-sort local-only --request-ring-depth 32"
```

**表5 UB运行时选项说明**

| 选项 | 作用 | 使用说明 |
|---|---|---|
| `--distance-policy pushdown` | 使用距离计算下推策略，由远端数据持有节点参与距离计算。 | 会影响本地计算与URMA跨节点协作方式。 |
| `--use-dot-norm` | 启用Dot/Norm相关距离计算优化。 | 支持的距离度量和精确计算方式需按对应UB算法版本确认。 |
| `--layer0-sort local-only` | 配置HNSW第0层的局部排序策略。 | 该选项的实际作用范围以算法运行时实现为准。 |
| `--request-ring-depth 32` | 将请求环深度设置为`32`。 | 这是运行时请求队列容量参数，**不是**全局图Shard数量。 |

`queryNode.ub`的启用由`queryNode.urma.globalIndex.enabled`控制，不需要额外增加UB总开关。`runtimeOptions`为组合选项字符串，可能覆盖部分独立UB参数，正式调优时需核对最终解析结果。

**搜索路由与转发策略：** `queryNode.ub.proxyShardRouting=true`将一个全局索引搜索请求的完整NQ批次分配到一个vchannel入口，避免按多个vchannel将同一批查询重复展开；`queryNode.ub.singleForwarder=true`使每个Collection只转发一次UB搜索请求，而不是每个vchannel各转发一次。这两项主要用于减少全局图场景下的不必要请求放大，并不意味着只使用一个全局图Shard。

**表6 Milvus数据写入与Segment配置参数**

| 参数名称 | 参数说明 | 当前配置值 | 本文32写入Shard测试配置 |
|---|---|---|---|
| `rootCoord.dmlChannelNum` | RootCoord启动时创建的DML消息通道数量。 | `16` | `32` |
| `proxy.maxShardNum` | 创建Collection时允许设置的最大写入Shard数量。 | `16` | `32` |
| `dataCoord.segment.maxSize` | 普通Segment的最大尺寸配置，单位MB。 | `1024` | `1024` |
| `dataCoord.segment.diskSegmentMaxSize` | 使用磁盘索引时的Segment最大尺寸，单位MB。 | `2048` | `2048` |
| `dataCoord.segment.sealProportion` | Segment封存时使用的大小比例阈值，与`maxSize`共同作用。 | `0.12` | `0.12` |
| `dataCoord.segment.sealProportionJitter` | Segment封存比例的随机浮动系数。 | `0.1` | `0.1` |

### 关键配置示例

以下是开启全局索引模式并复现32写入Shard场景时的**配置片段**。请根据实际URMA设备修改`device`，其余参数也应与当前补丁和驱动版本匹配；不能用此片段替换完整的`milvus.yaml`。

```yaml
queryNode:
  urma:
    device: "bonding_dev_0"
    eidIdx: 0
    uasid: 0
    failFast: true
    transportMode: rm
    globalIndex:
      enabled: true
      builder: faiss
  ub:
    runtimeOptions: "--distance-policy pushdown --use-dot-norm --layer0-sort local-only --request-ring-depth 32"
    proxyShardRouting: true
    singleForwarder: true

rootCoord:
  dmlChannelNum: 32

proxy:
  maxShardNum: 32
```

`queryNode.urma`与`queryNode.ub`是`queryNode`下的并列配置项；`bonding_dev_0`只是设备名称示例，不保证在所有服务器上存在。`rootCoord.dmlChannelNum=32`和`proxy.maxShardNum=32`用于本次32写入Shard测试，并非URMA全局图模式必须设置为32。实际配置可通过`user.yaml`覆盖，修改后应按当前Milvus版本的配置加载机制使其生效。

## 修订记录

| 文档版本 | 发布日期 | 修改说明 |
|---|---|---|
| 01 | 2026-12-30 | 第一次正式发布。|
