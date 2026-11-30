# 版本说明书

## 26.3.0

### 修改记录

| 文档版本 | 发布日期 | 修改说明 |
| --- | --- | --- |
| 01 | 2026-12-30 | 第一次正式发布。<br>- 首次发布Milvus URMA超节点全局分布式图检索特性。|

### 版本配套说明

#### 产品版本信息

| 产品名称 | 产品版本 |
| --- | --- |
| Kunpeng BoostKit | 26.3.0 |

#### 软件版本配套说明

| 特性名称 | 软件类型 | 版本 |
| --- | --- | --- |
| Milvus URMA超节点全局分布式图检索 | OS | openEuler 24.03 LTS SP3（ AArch64） |
| Milvus URMA超节点全局分布式图检索 | Milvus | 3.0.0（改造源码分支`Milvus-3.0.0-develop`） |
| Milvus URMA超节点全局分布式图检索 | URMA | UMDK-URMA、libummu等与宿主机驱动配套的版本 |
| Milvus URMA超节点全局分布式图检索 | K3s | v1.31.5+k3s1 |
| Milvus URMA超节点全局分布式图检索 | Conan | 2.25.1 |
| Milvus URMA超节点全局分布式图检索 | Go | 1.26.4（Linux  AArch64） |
| Milvus URMA超节点全局分布式图检索 | CMake | 3.31.12（Linux AArch64） |
| Milvus URMA超节点全局分布式图检索 | VectorDBBench | 源码Commit：`139f8a3d38fee6d3e8bd62ffbd8ea652b6172108` |

#### 硬件版本配套说明

| 特性名称 | 硬件项目 | 要求说明 |
| --- | --- | --- |
| Milvus URMA超节点全局分布式图检索 | 处理器 | 鲲鹏ARM64处理器 |
| Milvus URMA超节点全局分布式图检索 | 服务器 | 支持URMA通信的超节点服务器|

#### 病毒扫描结果

不涉及软件包发布，不涉及病毒扫描。

### 版本使用注意事项

本特性面向已配置URMA设备及驱动的鲲鹏ARM64服务器环境。Milvus改造版运行镜像需包含对应的URMA运行库，并在K3s中配置设备访问、共享内存及相关运行参数。

### 版本说明

#### 更新说明

##### Milvus URMA超节点全局分布式图检索

首次发布Milvus URMA超节点全局分布式图检索特性。

针对大规模向量检索中各节点独立构建索引、分片间图连接关系割裂等问题，本特性基于Milvus 3.0.0，在鲲鹏超节点环境下实现逻辑统一的分布式HNSW图检索。全局图按图数据归属分布在多个QueryNode，各节点共同承载图节点、邻接关系和向量数据，搜索过程中能够沿跨节点图边继续遍历。

本特性通过URMA提供跨节点内存访问和计算协作能力。QueryNode启动时初始化URMA资源并创建本地Jetty，通过etcd发布节点信息，利用Snapshot和Watch发现远端节点并建立连接。在检索过程中，可通过URMA READ获取远端图数据，也可将距离计算任务下推至持有向量数据的远端QueryNode，通过Mailbox及WRITE_NOTIFY等机制传递请求和结果。

本特性部署改造版Milvus，并使用VectorDBBench执行GIST-960向量数据的创建Collection、插入、索引构建、加载及检索测试。源码编译、镜像制作、四节点镜像导入、部署配置和测试参数详见配套特性指南。

#### 已解决的问题

无。

#### 遗留问题

无。

### 版本配套文档

| 文档名称 | 内容简介 | 交付形式 |
| --- | --- | --- |
| 《Milvus 3.0.0鲲鹏URMA超节点全局分布式图检索 特性指南》 | 本文档介绍Milvus URMA超节点全局分布式图检索特性的原理、环境要求、源码编译及VectorDBBench测试方法。 | 开源仓 |

### 获取文档的方法

您可以通过访问[开源仓](https://gitcode.com/boostkit/milvus/tree/master/docs/zh)浏览和获取相关文档。

## 25.1.RC1

### 修改记录

| 文档版本 | 发布日期       | 修改说明                                                                                                                                 |
| ---- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| 01   | 2025-06-30 |- 持续优化KBest算法，新增build\_index\_type、graph\_opt\_iter、reorder、adding\_pref、patience和level参数。<br>- 首次发布Milvus KScaNN优化特性。 |

### 版本配套说明

#### 产品版本信息

| 产品名称      | 产品版本     |
| --------- | -------- |
| Kunpeng BoostKit | 25.1.RC1 |

#### 软件版本配套说明

|特性名称|软件类型|版本|
|--|--|--|
|Milvus KBest优化、Milvus KScaNN优化|OS|openEuler 22.03 LTS SP3、openEuler 22.03 LTS SP4|
|Milvus KBest优化、Milvus KScaNN优化|Milvus|2.4.5|
|Milvus KBest优化|GCC|10.3.1|
|Milvus KScaNN优化|KSL|2.4.0|
|Milvus KScaNN优化|KScaNN|1.2.0|

#### 硬件版本配套说明

| 特性名称          | 硬件项目          | 要求说明                                      |
| ------------- | ------------- | ----------------------------------------- |
| Milvus KBest优化、Milvus KScaNN优化      | 处理器           | 鲲鹏920新型号处理器                  |

#### 病毒扫描结果

不涉及软件包发布，不涉及病毒扫描。

### 版本使用注意事项

无

### 版本说明

#### 更新说明

##### Milvus KBest优化

持续优化KBest算法，新增build\_index\_type、graph\_opt\_iter、reorder、adding\_pref、patience和level参数。新增参数的含义、取值范围与默认值见《Milvus KBest优化 特性指南》；本次为向后兼容的参数扩展，已部署的KBest索引与配置文件无需修改，升级后可按需重新构建索引以启用新增参数。

##### Milvus KScaNN优化

首次发布Milvus KScaNN优化特性。

由于鲲鹏芯片的架构差异，ScaNN算法的软硬件协同优势在鲲鹏服务器上无法完全发挥，因此推出KScaNN优化特性，用于优化ScaNN类算法在鲲鹏服务器上的性能表现。

#### 已解决的问题

无

#### 遗留问题

无

### 版本配套文档

|文档名称|内容简介|交付形式|
|--|--|--|
|《Milvus KBest优化 特性指南》|本文档提供Milvus使能KBest算法的环境要求、特性使能指导。|开源仓|
|《Milvus KScaNN优化 特性指南》|本文档提供Milvus使能KScaNN算法的环境要求、特性使能指导。|开源仓|

### 获取文档的方法

您可以通过访问[开源仓](https://gitcode.com/boostkit/milvus/tree/master/docs/zh)浏览和获取相关文档。

## 25.0.RC1

### 修改记录

| 文档版本 | 发布日期       | 修改说明                                                                                                                                 |
| ---- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| 01   | 2025-03-30 |- 首次发布Milvus KBest优化特性。<br>- 首次发布Milvus向量指令优化特性。 |

### 版本配套说明

#### 产品版本信息

| 产品名称      | 产品版本     |
| --------- | -------- |
| Kunpeng BoostKit | 25.0.RC1 |

#### 软件版本配套说明

|特性名称|软件类型|版本|
|--|--|--|
|Milvus KBest优化、Milvus向量指令优化|OS|openEuler 22.03 LTS SP3、openEuler 22.03 LTS SP4|
|Milvus KBest优化、Milvus向量指令优化|Milvus|2.4.5|
|Milvus KBest优化、Milvus向量指令优化|GCC|10.3.1|

#### 硬件版本配套说明

| 特性名称          | 硬件项目          | 要求说明                                      |
| ------------- | ------------- | ----------------------------------------- |
| Milvus KBest优化、Milvus向量指令优化      | 处理器           | 鲲鹏920新型号处理器                  |

#### 病毒扫描结果

不涉及软件包发布，不涉及病毒扫描。

### 版本使用注意事项

无

### 版本说明

#### 更新说明

##### Milvus KBest优化

首次发布Milvus KBest优化特性。

KBest（Kunpeng Blazing-fast embedding similarity search thruster）是鲲鹏自研的高效的图索引算法，通过量化、向量指令等方法优化了最近邻搜索的性能和精度，提供了对标开源Faiss HNSW算法的检索能力。通过在Milvus向量数据库中集成KBest索引算法，可以让用户在鲲鹏服务器上使用更高效的索引算法。

##### Milvus向量指令优化

首次发布Milvus向量指令优化特性。

SVE（Scalable Vector Extension，可伸缩向量扩展）是由ARM公司开发的一种指令集扩展，旨在通过向量化技术提升计算密集型应用的性能。PF（Prefetch，预取）是一种用于优化计算机系统性能的技术，主要用于减少处理器在等待内存数据时的空闲时间。

Milvus是业界领先的一种高性能、高扩展性的向量数据库，它提供强大的数据建模功能。在Milvus上使用HNSW算法或者ScaNN算法对数据集GIST进行测试时发现，两个向量之间求相似度的热点函数占比很高，而该热点函数存在大量循环和简单数学运算的操作，因此，使用SVE指令和PF可以有效地提高函数执行效率。

#### 已解决的问题

无

#### 遗留问题

无

### 版本配套文档

|文档名称|内容简介|交付形式|
|--|--|--|
|《Milvus KBest优化 特性指南》|本文档提供Milvus使能KBest算法的环境要求、特性使能指导。|开源仓|
|《Milvus向量指令优化 特性指南》|本文档提供Milvus使能向量指令优化的环境要求、特性使能指导。|开源仓|

### 获取文档的方法

您可以通过访问[开源仓](https://gitcode.com/boostkit/milvus/tree/master/docs/zh)浏览和获取相关文档。
