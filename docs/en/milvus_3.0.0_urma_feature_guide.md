# Milvus 3.0.0 Kunpeng URMA SuperPoD Global Distributed Graph Search Feature Guide

<!-- md-trans-meta sourceCommit=e6bcf9f800734ed4e33647ec235466bcd72ce900 translatedAt=2026-12-08T08:40:09.000Z pushedAt=2026-12-10T17:52:38.000Z -->

This document describes the Kunpeng Unified Remote Memory Access (URMA) SuperPoD global distributed graph search feature for Milvus 3.0.0. By applying the accompanying optimization patch to the open-source Milvus 3.0.0 source code and integrating the global Hierarchical Navigable Small World (HNSW) algorithm, the feature implements global graph data access and collaborative search across QueryNodes. The document contents cover the feature principles, source code acquisition, patch application, compilation method, and the VectorDBBench test method.

## Feature Description

### Overview

Traditional distributed vector search usually partitions vectors into different Segments or nodes, searches in their respective indexes, and then merges the results. A global distributed HNSW graph, in contrast, organizes vectors and adjacency relationships as a logically unified graph, and graph data is distributed across multiple QueryNodes by shard. Search can access remote data along graph edges that span shards, reducing the restriction that independent index boundaries place on global graph traversal.

This feature is intended for Kunpeng servers with URMA capabilities. It connects URMA resource management, remote node discovery, and communication mechanisms to Milvus, and works with the global HNSW algorithm to implement distributed graph search.

### Principles

- **Global graph organization**: The global HNSW maintains logically unified graph node IDs, entry points, and adjacency relationships. A query starts from the entry point and expands candidate nodes, and the traversal process can cross the shards where the graph data resides.
- **Cross-node communication**: A QueryNode initializes URMA resources, creates a local Jetty, publishes node information through etcd, and uses Snapshot/Watch to discover remote nodes and maintain connections.
- **Collaborative search**: Queries enter QueryNodes from the Milvus Proxy. For remote graph nodes, the required data can be obtained through URMA READ. In versions that support distance pushdown, remote nodes can also participate in distance calculation through mechanisms such as Mailbox and WRITE_NOTIFY, and the TopK results are finally returned.

```text
Client / VectorDBBench
        │
        ▼
   Milvus Proxy
        │
        ▼
     QueryNode ── Global HNSW search state
        │
   ┌────┴──────────┐
   ▼               ▼
Local shard     Remote shard
   │               │
Local access    URMA READ / distance pushdown
   └──────┬────────┘
          ▼
     Return TopK
```

### Application Scenarios

This feature applies to applications such as large-scale vector similarity search, semantic search, and knowledge base search in Kunpeng SuperPoD environments.

## Verified Environments

This document uses the Kunpeng AArch64 and openEuler 24.03 LTS SP3 environment as a reference. The specific hardware, URMA driver, and dependency versions must match the actual runtime environment.

**Table 1** Hardware requirements

| Item | Requirement |
| --- | --- |
| Processor | Kunpeng 950 |
| URMA | Available URMA devices, drivers, and remote communication capabilities |
| Network | URMA network connectivity between the servers that participate in search |

**Table 2** Software requirements

| Item | Version or Requirement | How to Obtain |
| --- | --- | --- |
| OS | openEuler 24.03 LTS SP3 (AArch64) | [openEuler download address](https://repo.huaweicloud.com/openeuler/openEuler-24.03-LTS-SP3/ISO/aarch64/openEuler-24.03-LTS-SP3-everything-aarch64-dvd.iso) |
| Milvus | Official source code `v3.0.0` | [Milvus v3.0.0](https://github.com/milvus-io/milvus/releases/tag/v3.0.0) |
| URMA runtime dependencies | UMDK-URMA, libummu, and other components that match the OS and driver | [openEuler software package repository](https://repo.openeuler.org/openEuler-24.03-LTS-SP3/update/aarch64/) |
| Milvus URMA patch | `0001-milvus-add-urma-global-hnsw-search.patch` | [Patch download address](https://gitcode.com/boostkit/milvus/blob/master/src/milvus-3.0.0/feature-patches/0001-milvus-add-urma-global-hnsw-search.patch) |
| Global HNSW algorithm | `gd-hnsw` version that matches the Milvus URMA patch | [gd-hnsw source code repository](https://gitcode.com/boostkit/gd-hnsw) |
| Compilation tools | Go, CMake, Conan, Rust, and Milvus dependencies | [Milvus v3.0.0 compilation instructions](https://github.com/milvus-io/milvus/blob/v3.0.0/DEVELOPMENT.md) |
| Test tool | VectorDBBench and the adaptation provided with this feature | [VectorDBBench source code](https://github.com/zilliztech/VectorDBBench) |

## Installing and Using the Feature

This feature is integrated into Milvus 3.0.0 in the form of a patch. **The patch must match the official `v3.0.0` source code baseline.** If the patch was generated based on another development branch, complete the adaptation first. Do not assume that it can be applied directly to the official version. If the global HNSW algorithm is provided as a separate repository or patch, it must also be integrated into the Milvus build system according to the integration instructions for the corresponding version.

1. Obtain the official Milvus 3.0.0 source code.

   Run the following commands on the Kunpeng AArch64 compilation server to obtain the Milvus source code.

   ```bash
   mkdir -p ~/milvus-urma
   cd ~/milvus-urma
   git clone --branch v3.0.0 --single-branch \
     https://github.com/milvus-io/milvus.git milvus
   cd milvus
   git describe --tags --exact-match
   git rev-parse HEAD
   ```

   `git describe` should output `v3.0.0`. This version corresponds to the official Milvus release source code, and the modified CI repository is not used.

2. Obtain and apply the optimization patch.

   Obtain `0001-milvus-add-urma-global-hnsw-search.patch` from the [BoostKit Milvus repository](https://gitcode.com/boostkit/milvus/blob/master/src/milvus-3.0.0/feature-patches/0001-milvus-add-urma-global-hnsw-search.patch). The following commands assume that the patch has been published in the root directory of the `src/milvus-3.0.0/feature-patches` branch and adapted to the official `v3.0.0`.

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

   `git apply --check` is used to confirm that the patch can be applied to the current source code. If the check fails, first verify the official `v3.0.0` baseline, the patch file, and whether the patch has already been applied. Do not skip the check and force the application. The release location and adaptation relationship described above must be verified by actual tests before formal release.

3. Obtain and integrate the global distributed HNSW algorithm.

   The global distributed HNSW algorithm is provided by the separate [gd-hnsw source code repository](https://gitcode.com/boostkit/gd-hnsw). After the Milvus URMA optimization patch is applied, replace the original algorithm code in the `internal/core/thirdparty/ub_hnsw` directory of the Milvus source code with the source code in the `gd_hnsw_urma` subdirectory of the algorithm repository.

   1. Obtain the source code of the global distributed HNSW algorithm.

      ```bash
      cd ~/milvus-urma

      git clone --branch master --single-branch \
        https://gitcode.com/boostkit/gd-hnsw.git gd-hnsw

      cd gd-hnsw
      git rev-parse HEAD
      ```

   2. Replace the global distributed HNSW algorithm code in Milvus.

      ```bash
      cd ~/milvus-urma/milvus

      # Replace only the ub_hnsw directory, without affecting other third-party dependencies.
      TARGET=internal/core/thirdparty/ub_hnsw
      SOURCE=~/milvus-urma/gd-hnsw/gd_hnsw_urma

      # Check that the algorithm project directory and the build file exist.
      test -f "$SOURCE/CMakeLists.txt" || exit 1

      # Check the files to be replaced first.
      rsync -av --delete --dry-run --exclude='.git' \
        "$SOURCE/" "$TARGET/"

      # Perform the complete replacement after confirmation.
      rsync -av --delete --exclude='.git' \
        "$SOURCE/" "$TARGET/"

      # Check the algorithm build file.
      test -f "$TARGET/CMakeLists.txt"
      ```

   > **NOTE:** The algorithm source code is located in the `gd_hnsw_urma` subdirectory, and the algorithm version must match the Milvus URMA patch. Before synchronization, confirm that no local modifications need to be retained in the target directory, to avoid leftover obsolete files or loss of valid modifications.

4. Build Milvus jointly.

   After applying the Milvus URMA optimization patch and replacing the global distributed HNSW algorithm source code, install the required build dependencies according to the [Milvus 3.0.0 official compilation instructions](https://github.com/milvus-io/milvus/blob/v3.0.0/DEVELOPMENT.md), and run the joint build in the Milvus source code root directory.

   ```bash
   cd ~/milvus-urma/milvus

   ENABLE_URMA=ON make milvus

   ls -lh bin/milvus
   ls -lh internal/core/output/lib/libmilvus_core.so
   ```

   The Milvus build system compiles the algorithm source code integrated in the `internal/core/thirdparty/ub_hnsw` directory and generates the Milvus executable program and related runtime libraries. After compilation is complete, you can enable the URMA global index search function following the instructions in "Configuration Description".

5. Test with VectorDBBench.

   Use the public GIST-960 dataset and the VectorDBBench version adapted for this feature to perform Collection creation, data insertion, HNSW index building, loading, and Search operations. For the complete steps of data download, HDF5 to Parquet conversion, VectorDBBench source code modification, and execution scripts, see the *Milvus Database VectorDBBench Test Guide (URMA Global Graph Search)*.

   After preparing the test tool and configuring the Milvus connection address, run the following command:

   ```bash
   /opt/milvus-urma/run-vectordbbench.sh
   ```

   The preceding script is created by following the accompanying test guide. Focus on QPS, query latency, and Recall. During the test, also check the server-side index metadata or run logs to confirm that global graph shards are loaded and that cross-node URMA access is enabled.

## Configuration Description

This feature involves two sets of configurations: Milvus runtime settings and VectorDBBench index and test parameters. The Milvus runtime parameters are based on the `configs/milvus.yaml` after the URMA patch is applied, and can be overridden through `user.yaml`. The "Current Value" in the following tables is taken from the provided modified configuration file. These values do not indicate that the official native Milvus 3.0.0 supports the extended configuration options, nor do they mean that these options apply to all deployment scenarios.

### Key Configurations and Enablement Relationship

To enable global distributed HNSW search, distinguish three phases: compilation, runtime, and index creation. None of the three can replace the others.

| Configuration Stage | Configuration Item | Purpose and Requirements |
| --- | --- | --- |
| Compilation | `ENABLE_URMA=ON` | Compiles URMA-related programs and runtime libraries after the URMA patch is applied and the `gd-hnsw` source code is integrated. |
| Runtime | `queryNode.urma.globalIndex.enabled: true` | Enables the global index search path and the associated URMA/UB runtime. Local URMA resources and remote communication must also be available. |
| Index creation | `global_index_shard_count=32` | Passed by VectorDBBench in the index creation request, indicating the target number of shards for the global HNSW graph. This is not a field in `milvus.yaml`. |

**Recommendations for key parameters** are as follows:

| Parameter | Configuration Requirements | Description |
| --- | --- | --- |
| `queryNode.urma.globalIndex.enabled` | Set to `true` when global index mode is enabled. | Compiling with URMA support but not enabling this option cannot be regarded as using the global search path. |
| `queryNode.urma.device` | Set according to the actual device on the host. | An empty string selects the first enumerated device. In multi-device environments, specifying the device explicitly is recommended. |
| `queryNode.urma.transportMode` | Use a mode supported by the driver. | The provided configuration uses `rm`. The comments in the original configuration state that the current driver does not accept `rc` for creating JFS. |
| `queryNode.urma.globalIndex.builder` | Keep consistent with the patch and algorithm versions. | The value in this configuration is `faiss`. Do not replace it with an unverified name. |
| `queryNode.ub.runtimeOptions` | Set according to the matching version. | Controls runtime behavior such as the distance calculation strategy and request buffering. Some options override independent settings. |
| `queryNode.ub.threads.*` | Can initially be left as `0`. | `0` means that the UB runtime automatically calculates the number of threads. |
| `queryNode.ub.cpuBindMode` | Can initially be left as `auto`. | Binds CPU cores according to the CPU topology. The actual effect depends on the available CPU set and NUMA layout. |

> **NOTICE:** Configuration values alone do not prove that global search takes effect. Check the index metadata, QueryNode logs, and URMA communication behavior to confirm that global graph shards are loaded and cross-node access has occurred.

**Table 3** URMA resource and global index configuration parameters

| Parameter | Description | Current Value |
| --- | --- | --- |
| `queryNode.urma.device` | Name of the local URMA device. If left empty, the first enumerated device is selected. Verify the device selection based on the actual environment. | `""` |
| `queryNode.urma.eidIdx` | EID index used when creating the URMA Context. | `0` |
| `queryNode.urma.uasid` | URMA address space identifier. When set to `0`, it is allocated by UMDK. | `0` |
| `queryNode.urma.failFast` | Indicates whether to make the QueryNode fail to start when URMA resource initialization or remote endpoint resolution fails. | `true` |
| `queryNode.urma.remoteNodes` | Optional static configuration of remote nodes, in the format `nodeID\|device\|eidIndex\|eid\|uasid`. Whether it needs to be set when automatic discovery is used depends on the actual implementation. | `""` |
| `queryNode.urma.jfcDepth` | Depth of the local completion queue JFC, which must not exceed the device capability. | `1024` |
| `queryNode.urma.jfsDepth` | Depth of the local send queue JFS, which must not exceed the device capability. | `1024` |
| `queryNode.urma.jfrDepth` | Depth of the local receive queue JFR, which must not exceed the device capability. | `1024` |
| `queryNode.urma.transportMode` | URMA transport mode. `rm` (reliable message) or `rc` (reliable connection) is supported. The comments in the current configuration state that the current driver requires `rm`. | `rm` |
| `queryNode.urma.globalIndex.enabled` | Indicates whether to enable global distributed index mode. `false` uses the native search flow; `true` enables the global index and the URMA/UB runtime. | `true` |
| `queryNode.urma.globalIndex.builder` | Configuration identifier of the global index build backend. The current file sets it to `faiss`; other optional values and their compatibility depend on the patch implementation used. | `faiss` |

**Table 4** UB search runtime configuration parameters

| Parameter | Description | Current Value |
| --- | --- | --- |
| `queryNode.ub.runtimeOptions` | Option string of the global index search runtime. It currently contains distance calculation pushdown, Dot/Norm-related optimization, the underlying adjacency sorting strategy, and the request ring depth configuration. The option string may override the corresponding independent configuration items. | See the example below |
| `queryNode.ub.threads.search` | Number of graph search worker threads. `0` indicates automatic determination. | `0` |
| `queryNode.ub.threads.distance` | Number of distance calculation worker threads. `0` indicates automatic determination. | `0` |
| `queryNode.ub.threads.readProgress` | Number of threads for processing URMA read operation progress. `0` indicates automatic determination. | `0` |
| `queryNode.ub.threads.rpcProgress` | Number of threads for processing RPC progress. `0` indicates automatic determination. | `0` |
| `queryNode.ub.cpuBindMode` | CPU binding mode. `auto` binds automatically according to the topology; `none` does not bind. | `auto` |
| `queryNode.ub.cpuLayout` | CPU layout strategy. The options are `contiguous`, `llc-isolated`, and `llc-spread`. | `contiguous` |
| `queryNode.ub.progressMode` | Progress handling strategy. `busy` uses busy polling; `adaptive` uses adaptive waiting. | `busy` |
| `queryNode.ub.allowedCpusSource` | Source of the available CPU set. `cgroup`, `yaml`, and `numa` are supported. | `cgroup` |
| `queryNode.ub.allowedCpus` | Specifies the CPU list when `allowedCpusSource=yaml`. | `"[]"` |
| `queryNode.ub.numaNode` | Specifies the NUMA node when `allowedCpusSource=numa`. | `0` |
| `queryNode.ub.proxyShardRouting` | Routes the complete NQ batch of a global index search request to a single vchannel, avoiding repeated expansion for all vchannels. | `true` |
| `queryNode.ub.singleForwarder` | Forwards a UB search request once per Collection instead of once per vchannel. | `true` |

The current `queryNode.ub.runtimeOptions` configuration is:

```yaml
queryNode:
  ub:
    runtimeOptions: "--distance-policy pushdown --use-dot-norm --layer0-sort local-only --request-ring-depth 32"
```

**Table 5** UB runtime option description

| Option | Function | Usage Notes |
| --- | --- | --- |
| `--distance-policy pushdown` | Uses the distance calculation pushdown strategy, in which the remote node that holds the data participates in distance calculation. | Affects how local computing and cross-node URMA collaboration work. |
| `--use-dot-norm` | Enables the Dot/Norm-related distance calculation optimization. | The supported distance metrics and the exact calculation method must be confirmed according to the corresponding UB algorithm version. |
| `--layer0-sort local-only` | Configures the local sorting strategy for HNSW Layer 0. | The actual scope of this option depends on the algorithm runtime implementation. |
| `--request-ring-depth 32` | Sets the request ring depth to `32`. | This is a runtime request queue capacity parameter, **not** the number of shards in the global graph. |

The enablement of `queryNode.ub` is controlled by `queryNode.urma.globalIndex.enabled`, and no additional global UB switch is required. `runtimeOptions` is a combined option string that may override some independent UB parameters. During formal tuning, verify the final parsing result.

**Search routing and forwarding strategies:** `queryNode.ub.proxyShardRouting=true` assigns the complete NQ batch of a global index search request to one vchannel entry, avoiding repeated expansion of the same batch of queries across multiple vchannels. `queryNode.ub.singleForwarder=true` makes each Collection forward a UB search request only once instead of once per vchannel. These two items are mainly used to reduce unnecessary request amplification in global graph scenarios. They do not mean that only one global graph shard is used.

**Table 6** Milvus data write and Segment configuration parameters

| Parameter | Description | Current Value | Configuration in the 32-Write-Shard Test in This Document |
| --- | --- | --- | --- |
| `rootCoord.dmlChannelNum` | Number of DML message channels created when RootCoord starts. | `16` | `32` |
| `proxy.maxShardNum` | Maximum number of write shards allowed when creating a Collection. | `16` | `32` |
| `dataCoord.segment.maxSize` | Maximum size of a normal Segment, in MB. | `1024` | `1024` |
| `dataCoord.segment.diskSegmentMaxSize` | Maximum size of a Segment when a disk index is used, in MB. | `2048` | `2048` |
| `dataCoord.segment.sealProportion` | Size ratio threshold used to seal a Segment, which works together with `maxSize`. | `0.12` | `0.12` |
| `dataCoord.segment.sealProportionJitter` | Random variation factor for the Segment sealing proportion. | `0.1` | `0.1` |

### Key Configuration Example

The following is a **configuration snippet** for enabling global index mode and reproducing the 32-write-shard scenario. Modify `device` according to the actual URMA device, and ensure that the other parameters match the current patch and driver versions. Do not use this snippet to replace the complete `milvus.yaml` file.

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

`queryNode.urma` and `queryNode.ub` are sibling configuration items under `queryNode`. `bonding_dev_0` is only an example device name and is not guaranteed to exist on all servers. `rootCoord.dmlChannelNum=32` and `proxy.maxShardNum=32` are used for the 32-write-shard test in this document and are not mandatory settings for URMA global graph mode. The actual configuration can be overridden by `user.yaml`. After making changes, apply them according to the configuration loading mechanism of the Milvus version in use.

## Change History

| Version | Date | Description |
| --- | --- | --- |
| 01 | 2026-12-30 | This is the first official release. |
