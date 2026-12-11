# Release Notes

<!-- md-trans-meta sourceCommit=68e8d64942524b4ca226c781328b9e772716f229 translatedAt=2026-12-08T08:40:09.000Z pushedAt=2026-12-10T17:52:38.000Z -->

## 26.3.0

### Change History

| Version | Date | Description |
| --- | --- | --- |
| 01 | 2026-12-30 | This is the first official release.<br>- Released the Milvus Unified Remote Memory Access (URMA) SuperPoD global distributed graph search feature. |

### Version Mapping

#### Product Version

| Product Name | Version |
| --- | --- |
| Kunpeng BoostKit | 26.3.0 |

#### Software Versions

| Feature Name | Software | Version |
| --- | --- | --- |
| Milvus URMA SuperPoD global distributed graph search | OS | openEuler 24.03 LTS SP3 (AArch64) |
| Milvus URMA SuperPoD global distributed graph search | Milvus | 3.0.0 (modified source code branch `Milvus-3.0.0-develop`) |
| Milvus URMA SuperPoD global distributed graph search | URMA | UMDK-URMA, libummu, and other versions that match the host driver |
| Milvus URMA SuperPoD global distributed graph search | K3s | v1.31.5+k3s1 |
| Milvus URMA SuperPoD global distributed graph search | Conan | 2.25.1 |
| Milvus URMA SuperPoD global distributed graph search | Go | 1.26.4 (Linux AArch64) |
| Milvus URMA SuperPoD global distributed graph search | CMake | 3.31.12 (Linux AArch64) |
| Milvus URMA SuperPoD global distributed graph search | VectorDBBench | Source code commit: `139f8a3d38fee6d3e8bd62ffbd8ea652b6172108` |

#### Hardware Versions

| Feature Name | Item | Requirement |
| --- | --- | --- |
| Milvus URMA SuperPoD global distributed graph search | Processor | Kunpeng AArch64 processor |
| Milvus URMA SuperPoD global distributed graph search | Server | SuperPoD server that supports URMA communication |

#### Virus Scan Results

Virus scanning is not involved because no software package is released.

### Important Notes

This feature is intended for Kunpeng AArch64 server environments where URMA devices and drivers have been configured. The modified Milvus runtime image must contain the corresponding URMA runtime libraries. Device access, shared memory, and related runtime parameters must be configured in K3s.

### Release Notes

#### Change Description

##### Milvus URMA SuperPoD Global Distributed Graph Search

The Milvus URMA SuperPoD global distributed graph search feature is released for the first time.

To address issues in large-scale vector search, such as independent index construction on individual nodes and fragmented graph connections across shards, this feature implements logically unified distributed Hierarchical Navigable Small World (HNSW) graph search in Kunpeng SuperPoD environments based on Milvus 3.0.0. The global graph is distributed across multiple QueryNodes according to graph data ownership. Each node jointly hosts graph nodes, adjacency relationships, and vector data, allowing searches to continue traversing across graph edges between nodes.

This feature uses URMA to provide cross-node memory access and computing collaboration capabilities. When a QueryNode starts, it initializes URMA resources and creates a local Jetty, publishes node information through etcd, and uses Snapshot and Watch to discover remote nodes and establish connections. During search, remote graph data can be obtained through URMA READ, or distance calculation tasks can be pushed down to remote QueryNodes that hold the vector data, with requests and results exchanged through mechanisms such as Mailbox and WRITE_NOTIFY.

This feature deploys a modified Milvus version and uses VectorDBBench to perform Collection creation, insertion, index building, loading, and search tests on the GIST-960 vector dataset. For details about source code compilation, image creation, four-node image import, deployment configuration, and test parameters, see the accompanying feature guide.

#### Resolved Issues

None

#### Known Issues

None

### Related Documentation

| Document | Description | Delivery Method |
| --- | --- | --- |
| Milvus 3.0.0 Kunpeng URMA SuperPoD Global Distributed Graph Search Feature Guide | Describes the principles, environment requirements, source code compilation, and VectorDBBench test method of the Milvus URMA SuperPoD global distributed graph search feature. | Open-source repository |

### Obtaining Documentation

Visit the [open-source repository](https://gitcode.com/boostkit/milvus/tree/master/docs/en) to view or download required documents.

## 25.1.RC1

### Change History

| Version | Date | Description |
| --- | --- | --- |
| 01 | 2025-06-30 | - Optimized the Kunpeng Blazing-fast embedding similarity search thruster (KBest) algorithm and added the `build_index_type`, `graph_opt_iter`, `reorder`, `adding_pref`, `patience`, and `level` parameters.<br>- Released the Milvus Kunpeng Scalable Nearest Neighbors (KScaNN) optimization feature. |

### Version Mapping

#### Product Version

| Product Name | Version |
| --- | --- |
| Kunpeng BoostKit | 25.1.RC1 |

#### Software Versions

| Feature Name | Software | Version |
| --- | --- | --- |
| Milvus KBest optimization and Milvus KScaNN optimization | OS | openEuler 22.03 LTS SP3 or openEuler 22.03 LTS SP4 |
| Milvus KBest optimization and Milvus KScaNN optimization | Milvus | 2.4.5 |
| Milvus KBest optimization | GCC | 10.3.1 |
| Milvus KScaNN optimization | KSL | 2.4.0 |
| Milvus KScaNN optimization | KScaNN | 1.2.0 |

#### Hardware Versions

| Feature Name | Item | Requirement |
| --- | --- | --- |
| Milvus KBest optimization and Milvus KScaNN optimization | Processor | Kunpeng 920 new model |

#### Virus Scan Results

Virus scanning is not involved because no software package is released.

### Important Notes

None

### Release Notes

#### Change Description

##### Milvus KBest Optimization

The KBest algorithm is continuously optimized and the `build_index_type`, `graph_opt_iter`, `reorder`, `adding_pref`, `patience`, and `level` parameters are added. For the meanings, value ranges, and default values of the new parameters, see the *Milvus KBest Optimization Feature Guide*. This is a backward-compatible parameter extension, and the deployed KBest indexes and configuration files do not need to be modified. After the upgrade, rebuild indexes as required to enable the new parameters.

##### Milvus KScaNN Optimization

The Milvus KScaNN optimization feature is released for the first time.

Due to the architectural differences in Kunpeng processors, the hardware-software collaboration advantages of the ScaNN algorithm cannot be fully realized on Kunpeng servers. To address this, the KScaNN optimization feature is introduced to enhance the performance of ScaNN-like algorithms on these servers.

#### Resolved Issues

None

#### Known Issues

None

### Related Documentation

| Document | Description | Delivery Method |
| --- | --- | --- |
| Milvus KBest Optimization Feature Guide | Describes the environment requirements and provides guidance on enabling the KBest algorithm in Milvus. | Open-source repository |
| Milvus KScaNN Optimization Feature Guide | Describes the environment requirements and provides guidance on enabling the KScaNN algorithm in Milvus. | Open-source repository |

### Obtaining Documentation

Visit the [open-source repository](https://gitcode.com/boostkit/milvus/tree/master/docs/en) to view or download required documents.

## 25.0.RC1

### Change History

| Version | Date | Description |
| --- | --- | --- |
| 01 | 2025-03-30 | - Released the Milvus KBest optimization feature.<br>- Released the Milvus vector instruction optimization feature. |

### Version Mapping

#### Product Version

| Product Name | Version |
| --- | --- |
| Kunpeng BoostKit | 25.0.RC1 |

#### Software Versions

| Feature Name | Software | Version |
| --- | --- | --- |
| Milvus KBest optimization and Milvus vector instruction optimization | OS | openEuler 22.03 LTS SP3 or openEuler 22.03 LTS SP4 |
| Milvus KBest optimization and Milvus vector instruction optimization | Milvus | 2.4.5 |
| Milvus KBest optimization and Milvus vector instruction optimization | GCC | 10.3.1 |

#### Hardware Versions

| Feature Name | Item | Requirement |
| --- | --- | --- |
| Milvus KBest optimization and Milvus vector instruction optimization | Processor | Kunpeng 920 new model |

#### Virus Scan Results

Virus scanning is not involved because no software package is released.

### Important Notes

None

### Release Notes

#### Change Description

##### Milvus KBest Optimization

The Milvus KBest optimization feature is released for the first time.

KBest is an efficient, Kunpeng-developed graph indexing algorithm. It optimizes the performance and accuracy of nearest neighbor search using techniques such as quantization and vector instructions, delivering search capabilities comparable to those of the open-source Faiss HNSW algorithm. By integrating KBest into the Milvus vector database, users can leverage a more efficient indexing algorithm on Kunpeng servers.

##### Milvus Vector Instruction Optimization

The Milvus vector instruction optimization feature is released for the first time.

Scalable Vector Extension (SVE) is an instruction extension developed by Arm to improve the performance of computing-intensive applications using vectorization. Prefetch (PF) is a technology used to enhance the computer system performance by reducing the idle time of a processor when it waits for memory data.

Milvus is an industry-leading vector database with high performance and scalability. It provides powerful data modeling capabilities. When the HNSW or ScaNN algorithm is used to test the GIST dataset on Milvus, it is found that the hotspot function for calculating the similarity between two vectors accounts for a large proportion of the execution time. The hotspot function involves a large quantity of loops and simple mathematical operations. Using SVE instructions and PF can effectively improve the function execution efficiency.

#### Resolved Issues

None

#### Known Issues

None

### Related Documentation

| Document | Description | Delivery Method |
| --- | --- | --- |
| Milvus KBest Optimization Feature Guide | Describes the environment requirements and provides guidance on enabling the KBest algorithm in Milvus. | Open-source repository |
| Milvus Vector Instruction Optimization Feature Guide | Describes the environment requirements and provides guidance on enabling the Milvus vector instruction optimization feature. | Open-source repository |

### Obtaining Documentation

Visit the [open-source repository](https://gitcode.com/boostkit/milvus/tree/master/docs/en) to view or download required documents.
