# CANN 9.3.0版本说明书（开发中）
<!-- npu="950,A3,910b,910,310p,310b" id21 -->
## 版本下载地址
<a href="https://www.hiascend.com/cann/download?versionId=810&ids=d806%2Ch0501%2Ch0601%2Ch0702&currentTab=0">快速安装地址</a>
## 版本配套说明

CANN软件版本配套表
<table style="text-align:center;">
  <tr>
    <th>CANN</th>
    <th>驱动版本（Ascend HDK）</th>
  </tr>
  <tr>
    <td>9.3.0</td>
    <td><a href="https://www.hiascend.com/hardware/firmware-drivers?ids=d803%2C89dda9ba9de741349efa03687a487678%2C22%2CAArch64%2Conline_Yum">26.3.0</a></td>
  </tr>
</table>

## 版本兼容性说明

CANN与Ascend HDK版本兼容
<table style="table-layout: fixed; width: 1350px; text-align:center;">
  <colgroup>
    <col style="width: 150px">
    <col style="width: 150px">
    <col style="width: 150px">
    <col style="width: 150px">
    <col style="width: 150px">
    <col style="width: 150px">
    <col style="width: 150px">
    <col style="width: 150px">
    <col style="width: 150px">
  </colgroup>
  <thead>
    <tr>
      <th rowspan="2">CANN</th>
      <th colspan="8">驱动版本（Ascend HDK）</th>
    </tr>
    <tr>
      <th>25.0.X</th>
      <th>25.2.X</th>
      <th>25.3.X</th>
      <th>25.5.X</th>
      <th>26.0.RC1/25.7.RC1</th>
      <th>26.1.1</th>
      <th>26.2.RC1</th>
      <th>26.3.0</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>8.5.2</td>
      <td>Y</td>
      <td>Y</td>
      <td>Y</td>
      <td>Y</td>
       <td>Y</td>
      <td>Y</td>
      <td>Y</td>
      <td>Y</td>
    </tr>
    <tr>
      <td>9.0.X</td>
      <td>Y</td>
      <td>Y</td>
      <td>Y</td>
      <td>Y</td>
       <td>Y</td>
      <td>Y</td>
      <td>Y</td>
       <td>Y</td>
    </tr>
    <tr>
      <td>9.1.X</td>
      <td>N</td>
      <td>Y</td>
      <td>Y</td>
      <td>Y</td>
      <td>Y</td>
      <td>Y</td>
      <td>Y</td>
       <td>Y</td>
    </tr>
     <tr>
      <td>9.2.X</td>
      <td>N</td>
      <td>N</td>
      <td>Y</td>
      <td>Y</td>
      <td>Y</td>
      <td>Y</td>
      <td>Y</td>
        <td>Y</td>
    </tr>
     <tr>
      <td>9.3.0</td>
      <td>N</td>
      <td>N</td>
      <td>N</td>
      <td>Y</td>
      <td>Y</td>
      <td>Y</td>
      <td>Y</td>
       <td>Y</td>
    </tr>
  </tbody>
</table>

## CANN软件包内部配套关系

### CANN组合配套关系

CANN 9.3.0包含Toolkit包、算子包（ops）、加速库（NNAL）3个组合包。CANN组合包与子包的配套关系如下，其中7个子包支持独立升级，用户可根据需求灵活安装。

<table>
  <thead>
    <tr>
      <th>CANN组合包</th>
      <th>子包名称</th>
     <th>子包描述</th>
      <th>子包版本号</th>
      <th>架构</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="24">Toolkit</td>
      <td>ascendnpu-ir</td>
      <td>昇腾MLIR编译底座子包</td>
      <td>2.0.0</td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>cann-acl-extend</td>
      <td>ACL扩展子包</td>
      <td>9.3.0</td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>cann-aoe</td>
      <td>AOE调优工具子包</td>
      <td>9.3.0</td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>cann-asc-devkit</td>
      <td>Ascend C编程语言开发套件子包</td>
      <td><a href="https://gitcode.com/cann/asc-devkit/tags/v9.3.0">9.3.0</a></td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>cann-asc-tools</td>
      <td>Ascend C算子调试工具子包</td>
      <td><a href="https://gitcode.com/cann/asc-tools/tags/v9.3.0">9.3.0</a></td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>cann-bisheng-compiler</td>
      <td>毕昇编译器子包</td>
      <td>9.3.0</td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>cann-dflow-executor</td>
      <td>Dflow执行器子包</td>
      <td><a href="https://gitcode.com/cann/ge/tags/v9.3.0">9.3.0</a></td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>cann-ge-compiler</td>
      <td>图编译器子包</td>
      <td><a href="https://gitcode.com/cann/ge/tags/v9.3.0">9.3.0</a></td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>cann-ge-executor</td>
      <td>图执行器子包</td>
      <td><a href="https://gitcode.com/cann/ge/tags/v9.3.0">9.3.0</a></td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>cann-graph-autofusion</td>
      <td>图自动融合子包</td>
      <td><a href="https://gitcode.com/cann/graph-autofusion/tags/v9.3.0">9.3.0</a></td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>cann-hcomm</td>
      <td>基础通信库子包</td>
      <td><a href="https://gitcode.com/cann/hcomm/tags/v9.3.0">9.3.0</a></td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>cann-metadef</td>
      <td>基础数据服务子包</td>
      <td><a href="https://gitcode.com/cann/metadef/tags/v9.3.0">9.3.0</a></td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>cann-ncs</td>
      <td>NCS调优工具子包</td>
      <td>9.3.0</td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>cann-npu-runtime</td>
      <td>NPU运行时子包</td>
      <td><a href="https://gitcode.com/cann/runtime/tags/v9.3.0">9.3.0</a></td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>cann-oam-tools</td>
      <td>运维工具子包</td>
      <td><a href="https://gitcode.com/cann/oam-tools/tags/v9.3.0">9.3.0</a></td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>cann-opbase</td>
      <td>算子基础框架子包</td>
      <td><a href="https://gitcode.com/cann/opbase/tags/v9.3.0">9.3.0</a></td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>cann-pto-as</td>
      <td>PTO虚拟指令汇编器子包</td>
      <td>9.3.0</td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>cann-pto-isa</td>
      <td>PTO虚拟指令集子包</td>
      <td><a href="https://gitcode.com/cann/pto-isa/tags/v9.3.0">9.3.0</a></td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>cann-pypto</td>
      <td>PyPTO编程范式子包</td>
      <td><a href="https://gitcode.com/cann/pypto/tags/v9.3.0">9.3.0</a></td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>cann-simulator</td>
      <td>仿真工具子包</td>
      <td>9.3.0</td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>cann-tbe-tik</td>
      <td>TBE算子开发子包</td>
      <td>9.3.0</td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>mindstudio-toolkit</td>
      <td>MindStudio调试调优工具子包</td>
      <td>26.2.0</td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>pyACL</td>
      <td>ACL Python接口算子库子包</td>
      <td>9.3.0</td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>test-ops</td>
      <td>压测算子库子包</td>
      <td>9.3.0</td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td rowspan="10">算子包（ops）</td>
      <td>cann-dvpp</td>
      <td>数字视觉预处理子包</td>
      <td>9.3.0</td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>cann-opbase</td>
      <td>算子基础框架子包</td>
      <td><a href="https://gitcode.com/cann/opbase/tags/v9.3.0">9.3.0</a></td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>ops-legacy</td>
      <td>legacy算子库子包</td>
      <td>9.3.0</td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>cann-hccl</td>
      <td>集合通信算子库子包</td>
      <td><a href="https://gitcode.com/cann/hccl/tags/v9.3.0">9.3.0</a></td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>cann-hixl</td>
      <td>单边通信库子包</td>
      <td><a href="https://gitcode.com/cann/hixl/tags/v9.3.0">9.3.0</a></td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>ops-cv</td>
      <td>cv算子库子包</td>
      <td><a href="https://gitcode.com/cann/ops-cv/tags/v9.3.0">9.3.0</a></td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>ops-math</td>
      <td>math算子库子包</td>
      <td><a href="https://gitcode.com/cann/ops-math/tags/v9.3.0">9.3.0</a></td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>ops-nn</td>
      <td>nn算子库子包</td>
      <td><a href="https://gitcode.com/cann/ops-nn/tags/v9.3.0">9.3.0</a></td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>ops-transformer</td>
      <td>transformer算子库子包</td>
      <td><a href="https://gitcode.com/cann/ops-transformer/tags/v9.3.0">9.3.0</a></td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>ops-ras</td>
      <td>ras算子库子包</td>
      <td><a href="https://gitcode.com/cann/ops-ras/tags/v9.3.0">9.3.0</a></td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td rowspan="2">加速库（NNAL）</td>
      <td>atb</td>
      <td>Transformer高性能融合算子包</td>
      <td><a href="https://gitcode.com/cann/ascend-transformer-boost/tags/v9.3.0">9.3.0</a></td>
      <td>arm/x86</td>
    </tr>
    <tr>
      <td>sip</td>
      <td>信号处理领域算子库子包</td>
      <td><a href="https://gitcode.com/cann/sip/tags/v9.3.0">9.3.0</a></td>
      <td>arm/x86</td>
    </tr>
  </tbody>
</table>

### CANN ops与Toolkit配套关系

CANN ops包已与Toolkit解耦，支持独立升级，用户可根据使用需求灵活安装。

|ops版本  |配套toolkit版本  |
|--|--|
| [ascend-cann-ops 9.3.0](https://www.hiascend.com/developer/download/community/result?module=cann&cann=9.3.0) | [ascend-cann-toolkit 9.3.0](https://www.hiascend.com/developer/download/community/result?module=cann&cann=9.3.0)<br> [ascend-cann-toolkit 9.2.x](https://www.hiascend.com/developer/download/community/result?module=cann)<br>  [ascend-cann-toolkit 9.1.x](https://www.hiascend.com/developer/download/community/result?module=cann)<br> [ascend-cann-toolkit 9.0.x](https://www.hiascend.com/developer/download/community/result?module=cann)<br>[ascend-cann-toolkit 8.5.2](https://www.hiascend.com/developer/download/community/result?module=cann&cann=8.5.2) |
| [ascend-cann-ops 9.2.x](https://www.hiascend.com/developer/download/community/result?module=cann&cann=9.3.0) | [ascend-cann-toolkit 9.3.0](https://www.hiascend.com/developer/download/community/result?module=cann&cann=9.3.0)<br> [ascend-cann-toolkit 9.2.x](https://www.hiascend.com/developer/download/community/result?module=cann)<br>  [ascend-cann-toolkit 9.1.x](https://www.hiascend.com/developer/download/community/result?module=cann)<br> [ascend-cann-toolkit 9.0.x](https://www.hiascend.com/developer/download/community/result?module=cann)<br>[ascend-cann-toolkit 8.5.2](https://www.hiascend.com/developer/download/community/result?module=cann&cann=8.5.2) |
| [ascend-cann-ops 9.1.x](https://www.hiascend.com/developer/download/community/result?module=cann) | [ascend-cann-toolkit 9.3.0](https://www.hiascend.com/developer/download/community/result?module=cann&cann=9.3.0)<br> [ascend-cann-toolkit 9.2.x](https://www.hiascend.com/developer/download/community/result?module=cann)<br> [ascend-cann-toolkit 9.1.x](https://www.hiascend.com/developer/download/community/result?module=cann)<br> [ascend-cann-toolkit 9.0.x](https://www.hiascend.com/developer/download/community/result?module=cann)<br>[ascend-cann-toolkit 8.5.2](https://www.hiascend.com/developer/download/community/result?module=cann&cann=8.5.2) |
| [ascend-cann-ops 9.0.x](https://www.hiascend.com/developer/download/community/result?module=cann) | [ascend-cann-toolkit 9.3.0](https://www.hiascend.com/developer/download/community/result?module=cann&cann=9.3.0)<br> [ascend-cann-toolkit 9.2.x](https://www.hiascend.com/developer/download/community/result?module=cann)<br> [ascend-cann-toolkit 9.1.x](https://www.hiascend.com/developer/download/community/result?module=cann)<br> [ascend-cann-toolkit 9.0.x](https://www.hiascend.com/developer/download/community/result?module=cann)<br>[ascend-cann-toolkit 8.5.2](https://www.hiascend.com/developer/download/community/result?module=cann&cann=8.5.2) |
| [ascend-cann-ops 8.5.2](https://www.hiascend.com/developer/download/community/result?module=cann&cann=8.5.2) | [ascend-cann-toolkit 9.3.0](https://www.hiascend.com/developer/download/community/result?module=cann&cann=9.3.0)<br> [ascend-cann-toolkit 9.2.x](https://www.hiascend.com/developer/download/community/result?module=cann)<br> [ascend-cann-toolkit 9.1.x](https://www.hiascend.com/developer/download/community/result?module=cann)<br> [ascend-cann-toolkit 9.0.x](https://www.hiascend.com/developer/download/community/result?module=cann)<br>[ascend-cann-toolkit 8.5.2](https://www.hiascend.com/developer/download/community/result?module=cann&cann=8.5.2) |

### CANN ops组合包内可独立升级子包配套关系

| CANN子包版本                                                 | 版本源码标签                                                 | 配套CANN版本                           |
| ------------------------------------------------------------ | ------------------------------------------------------------ | -------------------------------------- |
| [cann-ops-math 9.3.0](https://ascend.devcloud.huaweicloud.com/cann/run/software/9.3.0/) | [v9.3.0](https://gitcode.com/cann/ops-math/tags/v9.3.0)      | CANN 9.3.0<br>CANN 9.2.x<br>CANN 9.1.x<br>CANN 9.0.x<br>CANN 8.5.2 |
| [cann-ops-nn 9.3.0](https://ascend.devcloud.huaweicloud.com/cann/run/software/9.3.0/) | [v9.3.0](https://gitcode.com/cann/ops-nn/tags/v9.3.0)        | CANN 9.3.0<br>CANN 9.2.x<br>CANN 9.1.x<br>CANN 9.0.x<br>CANN 8.5.2 |
| [cann-ops-cv 9.3.0](https://ascend.devcloud.huaweicloud.com/cann/run/software/9.3.0/) | [v9.3.0](https://gitcode.com/cann/ops-cv/tags/v9.3.0)        | CANN 9.3.0<br>CANN 9.2.x<br>CANN 9.1.x<br>CANN 9.0.x<br>CANN 8.5.2 |
| [cann-ops-transformer 9.3.0](https://ascend.devcloud.huaweicloud.com/cann/run/software/9.3.0/) | [v9.3.0](https://gitcode.com/cann/ops-transformer/tags/v9.3.0) | CANN 9.3.0<br>CANN 9.2.x<br>CANN 9.1.x<br>CANN 9.0.x<br>CANN 8.5.2 |
| [cann-hccl 9.3.0](https://ascend.devcloud.huaweicloud.com/cann/run/software/9.3.0/) | [v9.3.0](https://gitcode.com/cann/hccl/tags/v9.3.0)          | CANN 9.3.0<br>CANN 9.2.x<br>CANN 9.1.x<br>CANN 9.0.x<br>CANN 8.5.2 |
| [cann-hixl 9.3.0](https://ascend.devcloud.huaweicloud.com/cann/run/software/9.3.0/) | [v9.3.0](https://gitcode.com/cann/hixl/tags/v9.3.0)          | CANN 9.3.0<br>CANN 9.2.x<br>CANN 9.1.x<br>CANN 9.0.x<br>CANN 8.5.2 |
| [cann-ops-ras 9.3.0](https://ascend.devcloud.huaweicloud.com/cann/run/software/9.3.0/) | [v9.3.0](https://gitcode.com/cann/ops-ras/tags/v9.3.0)          | CANN 9.3.0<br>CANN 9.2.x<br>CANN 9.1.x<br>CANN 9.0.x |

子包独立升级的具体操作请参考[子包独立升级](https://www.hiascend.com/document/detail/zh/CANNCommunityEdition/920/softwareinst/instg/instg_0030.html)。要求ops子包版本>=ops组合包版本。
<!-- end id21 -->
## 关键特性

<!-- npu="A3,910b" id84 -->
- **长上下文稀疏注意力优化：** <term>Atlas A2系列产品</term>和<term>Atlas A3系列产品</term>支持两级稀疏索引，先筛选相关 KV 块，再在候选块内选取 Token，缩小索引搜索范围，降低长上下文场景的索引计算开销。查看[两级稀疏索引](https://gitcode.com/cann/ops-transformer/blob/9.3.0/attention/quant_sparse_lightning_indexer/docs/aclnnQuantSparseLightningIndexer.md)。
<!-- end id84 -->

<!-- npu="950,A3,910b" id89 -->
- **大词表训练内存优化：** <term>Atlas A2系列产品</term>、<term>Atlas A3系列产品</term>和<term>Ascend 950PR&950DT系列产品</term>支持分块计算交叉熵和隐状态梯度，无需生成完整的词表得分张量，降低大词表模型训练时的峰值内存占用。查看[分块损失计算](https://gitcode.com/cann/ops-nn/blob/9.3.0/loss/chunk_loss/docs/aclnnChunkLoss.md)。
<!-- end id89 -->

<!-- npu="950" id85 -->
- **低精度训练与推理能力扩展：** <term>Ascend 950PR&950DT系列产品</term>扩展了 LLM 和多模态模型的低精度计算能力。前向计算可将矩阵乘或 MoE 门控激活与再量化融合，减少中间结果写回内存。视频生成等采用块稀疏注意力的场景支持 MXFP8 计算；采用 MLA 的 LLM 可使用 FP8 或 HiFloat8 格式的 KV Cache，降低推理缓存占用。模型部署时，权重预处理支持更多 INT8、FP8 和 FP4 格式。查看[量化矩阵乘融合](https://gitcode.com/cann/ops-nn/blob/9.3.0/matmul/quant_matmul_activation_quant/docs/aclnnQuantMatmulActivationQuantV2.md)、[MoE 门控量化](https://gitcode.com/cann/ops-nn/blob/9.3.0/quant/situ_glu_group_quant/docs/aclnnSituGluGroupQuant.md)、[块稀疏注意力](https://gitcode.com/cann/ops-transformer/blob/9.3.0/attention/block_sparse_attention/docs/torchapi_block_sparse_attention.md)、[量化 MLA](https://gitcode.com/cann/ops-transformer/blob/9.3.0/attention/quant_flash_mla/docs/torchapi_quant_flash_mla.md)和[权重预处理](https://gitcode.com/cann/ops-math/blob/9.3.0/conversion/weight_quant_preprocess/docs/aclnnWeightQuantPreprocess.md)。
<!-- end id85 -->

<!-- npu="950,A3,910b" id86 -->
- **新型 LLM 架构算子支持：** 简化多路残差和条件记忆模块的接入。<term>Atlas A2系列产品</term>、<term>Atlas A3系列产品</term>和<term>Ascend 950PR&950DT系列产品</term>支持在 mHC 正向和反向计算中复用上一层的预混合系数。<term>Ascend 950PR&950DT系列产品</term>还支持对 Engram 查表得到的记忆特征执行门控运算，再写入残差流。查看[mHC 多路残差](https://gitcode.com/cann/ops-transformer/blob/9.3.0/mhc/mhc_pre_sinkhorn/docs/aclnnMhcPreSinkhornV2.md)和[Engram 条件记忆](https://gitcode.com/cann/ops-transformer/blob/9.3.0/engram/engram_gate/docs/aclnnEngramGate.md)。
<!-- end id86 -->

<!-- npu="950" id88 -->
- **大规模集群通信优化：** <term>Ascend 950PR&950DT系列产品</term>支持多 root 建链，分摊大通信域的初始化压力；新增对称内存接口，支持在 Host 侧获取 Device 侧 LD/ST 对称内存指针；多个通信域可共享 `cclBuffer`，降低 HBM 占用。设备资源允许且 HCOMM 版本配套时，`AlltoAllV` 可自动扩充 CCU 调度资源，减少回退到 AI CPU 的情况。查看[多 root 建链](https://gitcode.com/cann/hcomm/blob/9.3.0/docs/zh/api_ref/comm_mgr_c/HcclCommInitRootInfoScalable.md)、[对称内存新接口](https://gitcode.com/cann/hcomm/blob/7d690467511e95809013a70156aee15ef6128143/docs/zh/api_ref/comm_mgr_c/HcclSymWinGetPeerDevicePointer.md)、[跨通信域共享 cclBuffer](https://gitcode.com/cann/hcomm/blob/c7b765664bd3fb081bfc33c2da6d2f282a1a74a7/docs/zh/api_ref/comm_mgr_c/data_type_definition/HcclCommConfig.md)和[CCU 自动扩容](https://gitcode.com/cann/hccl/blob/9.3.0/docs/zh/user_guide/hccl_env/HCCL_OP_EXPANSION_MODE.md)。
<!-- end id88 -->

## 新增特性

### 公共模块
- CANN适配不同昇腾硬件产品，新增OS兼容性支持：
<!-- npu="950,A3" id5 -->
  - Atlas 350 加速卡适配Ubuntu 22.04（5.15.0-100-generic 内核）、openEuler 24.03 LTS SP3。
  - Atlas 850E超节点适配BCLinux 25。
  - Atlas 950 SuperPoD超节点、Atlas 850超节点、Atlas 850E超节点适配CTYunOS 25.07。
  - Atlas 950 UBX适配Velinux2.0（5.15.152.ve.7u4 内核）。
  - Atlas 950 SuperPoD超节点适配Ubuntu 24.04（kernel-6.6.0-145.3.34.165.oe2403sp3.aarch64内核）。
  - Atlas 950 SuperPoD超节点、Atlas 850超节点、Atlas 850E超节点适配openEuler 24.03 LTS SP3（kernel-6.6.0-145.3.34.165 内核）。
  - Atlas 950 SuperPoD超节点适配Kylin V11。
  - Atlas 900 A3 SuperPoD超节点、Atlas 800I A3、Atlas 800T A3适配openEuler 24.03 LTS SP3。
<!-- end id5 -->
<!-- npu="910b" id67 -->
  - Atlas 800I A2适配openEuler 24.03 LTS SP3。
<!-- end id67 -->

### 算子库
<!-- npu="950,A3,910b" id68 -->
#### ops-math库
<!-- npu="950" id6 -->
- Ascend 950PR&950DT系列产品适配与场景支持：

  - 新增算子：

    - 新增 `rrelu_with_noise` 算子，支持带噪声的 RReLU 激活计算（[!8028](https://gitcode.com/cann/ops-math/pull/8028)）。
    - 新增 `reduce_std` 算子，支持标准差归约计算（[!7303](https://gitcode.com/cann/ops-math/pull/7303)）。

  - 算子功能增强：

    - `HistogramV2` 新增 BF16 数据类型支持，提升直方图统计场景的数据覆盖与计算精度（[!7174](https://gitcode.com/cann/ops-math/pull/7174)）。
    - `WeightQuantPreprocess` 的 MM MX A8W4 数据流新增 ScaleB NZ 支持，提升量化权重量化预处理场景的易用性（[!7234](https://gitcode.com/cann/ops-math/pull/7234)）。

  - 性能优化：

    - 优化 `Sinh` 算子执行性能（[!7368](https://gitcode.com/cann/ops-math/pull/7368)）。
    - 提升 `Cholesky` 算子大批量矩阵分解场景的性能（[!7361](https://gitcode.com/cann/ops-math/pull/7361)）。

<!-- end id6 -->
<!-- npu="A3,910b" id7 -->
- Atlas A2系列产品和Atlas A3系列产品适配与场景支持：

  - 新增算子：
    - 新增SelectTopk算子，提供指定轴上的最大/最小K元素选择、区间选择和可配置输出（[!7557](https://gitcode.com/cann/ops-math/pull/7557)）。
    - SortWithIndex算子新增A2A3支持，优化TopK长序列输出有序场景内存和性能（[!7183](https://gitcode.com/cann/ops-math/pull/7183)）。
    - 新增 `Hypot` 算子，支持稳定的二维欧几里得范数计算（[!6683](https://gitcode.com/cann/ops-math/pull/6683)）。
  - 算子功能增强：
    - RadixTopk算子支持输出int64类型，提升多模态场景竞争力（[!6335](https://gitcode.com/cann/ops-math/pull/6335)）。
    - reduce_sum、reduce_mean算子支持多轴batch一致性，保证RL场景一致性（[!120](https://gitcode.com/cann/ops-batchinvariant/pull/120)）（[!121](https://gitcode.com/cann/ops-batchinvariant/pull/121)）。
    - aclnnInplaceOne、aclnnInplaceZero支持uint32、uint64，提升接口易用性（[!7014](https://gitcode.com/cann/ops-math/pull/7014)）（[!7016](https://gitcode.com/cann/ops-math/pull/7016)）。
  - 性能优化：
    - RadixTopk实现DeepSelect算法优化Topk性能（[!7277](https://gitcode.com/cann/ops-math/pull/7277)）。
<!-- end id7 -->
- 工程优化：
  - 支持按芯片架构统一算子注册与编译配置，简化多平台算子构建流程，提升多架构适配效率（[!7080](https://gitcode.com/cann/ops-math/pull/7080)、[!7608](https://gitcode.com/cann/ops-math/pull/7608)、[!7502](https://gitcode.com/cann/ops-math/pull/7502)）。
<!-- end id68 -->
<!-- npu="950" id8 -->
#### ops-cv库

- Ascend 950PR&950DT系列产品适配与场景支持：

  - 算子适配：

    - `RoiAlignRotated`、`RotatedFeatureAlign`、`RotatedFeatureAlignGrad` 新增适配支持（[!1505](https://gitcode.com/cann/ops-cv/pull/1505)、[!1483](https://gitcode.com/cann/ops-cv/pull/1483)、[!1361](https://gitcode.com/cann/ops-cv/pull/1361)）。

  - 新增算子：

    - CIOU，新增ascend C实现，并开放bBoxes数目为1024倍数的限制（[!2494](https://gitcode.com/cann/ops-cv/pull/2494)）。
    - 新增 ROIAlign 算子，完善目标检测 ROI 对齐场景支持（[!1310](https://gitcode.com/cann/ops-cv/pull/1310)）。

  - 算子功能增强：

    - CombinedNonMaxSuppression新增FP16数据类型支持，放宽iouThreshold值域及候选框数量限制（[!1627](https://gitcode.com/cann/ops-cv/pull/1627)）。

  - 性能优化：

    - CombinedNonMaxSuppression优化归约、数据搬运和Workspace使用，提升目标检测后处理性能（[!1712](https://gitcode.com/cann/ops-cv/pull/1712)）。
    - 优化 `ThreeInterpolateBackward` 执行性能，提升精度稳定性（[!3682](https://gitcode.com/cann/ops-cv/pull/3682)）。
    - 提升 `Yolo` 算子在多种模式、数据类型和 shape 场景下的执行性能（[!3594](https://gitcode.com/cann/ops-cv/pull/3594)）。
    - 优化 `Rasterizer` 算子的执行性能（[!3773](https://gitcode.com/cann/ops-cv/pull/3773)）。
    - 优化 `Dilation2DBackpropFilter` 计算精度与小 shape 场景性能（[!3728](https://gitcode.com/cann/ops-cv/pull/3728)）。

  - 新增特性：

    - ONNX插件消除对protobuf的依赖（[!1414](https://gitcode.com/cann/ops-cv/pull/1414)、[!2026](https://gitcode.com/cann/ops-cv/pull/2026)、[!2027](https://gitcode.com/cann/ops-cv/pull/2027)、[!2028](https://gitcode.com/cann/ops-cv/pull/2028)）。
- 工程优化：
  - 支持按芯片架构统一算子注册与编译配置，简化多平台算子构建流程，提升多架构适配效率（[!2500](https://gitcode.com/cann/ops-cv/pull/2500)、[!2387](https://gitcode.com/cann/ops-cv/pull/2387)）。
<!-- end id8 -->

#### opbase库
<!-- npu="950,A3,910b,910,310p,310b" id22 -->
- 新增特性：
  - ACLNN框架支持强一致性与Batch一致性配置，并支持确定性计算与一致性开关在算子级动态生效（[!631](https://gitcode.com/cann/opbase/pull/631)、[!643](https://gitcode.com/cann/opbase/pull/643)）。
  - ACLNN 自动框架支持 simplifiedKey 算子 kernel 查找，提升算子 kernel 匹配效率（[!1117](https://gitcode.com/cann/opbase/pull/1117)）。
  - 支持 hifloat4 与 hifloat4_scale 数据类型，扩展低精度计算场景数据类型能力（[!1002](https://gitcode.com/cann/opbase/pull/1002)）。
  - ACLNN 支持 AICPU workspace tiling，提升 AICPU 算子 workspace 适配能力（[!1010](https://gitcode.com/cann/opbase/pull/1010)）。
  - DirectInvoke 支持执行缓存回放，降低重复执行场景的调度与准备开销（[!973](https://gitcode.com/cann/opbase/pull/973)）。
  - ACLNN 手写框架支持按算子级上报 profiling，提升算子级性能分析定位能力（[!934](https://gitcode.com/cann/opbase/pull/934)）。
  - 完善 Reduce 类算子调度扩展能力，支持按场景预留栈区资源（[!1201](https://gitcode.com/cann/opbase/pull/1201)）。
  - 支持 AICPU 算子常量折叠，扩展常量折叠场景覆盖（[!751](https://gitcode.com/cann/opbase/pull/751)）。
  - OOM storage shape 支持非连续输入场景（[!842](https://gitcode.com/cann/opbase/pull/842)）。
  - 新增空 perm 场景的 Transpose 图融合优化，提升模型执行效率（[!1079](https://gitcode.com/cann/opbase/pull/1079)）。
<!-- end id22 -->
<!-- npu="950" id24 -->
- 性能优化：
  - ReduceProd模板在AR模式归约为单个元素的场景采用树形归约，优化累乘性能（[!690](https://gitcode.com/cann/opbase/pull/690)）。
  - 优化 Reduce 类算子执行性能，提升批量归约场景效率（[!1113](https://gitcode.com/cann/opbase/pull/1113)）。
  - 优化 AICPU task 缓存管理，提升高频任务场景下的缓存命中与执行效率（[!1039](https://gitcode.com/cann/opbase/pull/1039)）。
<!-- end id24 -->
- 工程优化：
  - 完善芯片架构与 SoC 型号映射配置及双语文档，提升多架构配置覆盖与文档一致性（[!1115](https://gitcode.com/cann/opbase/pull/1115)）。
<!-- npu="950,A3,910b" id69 -->
#### ops-nn库
<!-- npu="A3,910b" id9 -->
- Atlas A2系列产品和Atlas A3系列产品适配与场景支持：
  - 性能优化：
    - ScatterNdUpdate针对重复索引集中在少量目标行的场景，优化核间负载均衡，减少更新数据的重复搬运（[!14621](https://gitcode.com/cann/ops-nn/pull/14621)）。
  - 新增算子：
    - UnionSparseGen，面向MiniMax稀疏注意力（MSA）推理前处理，将同一请求内相邻Query选中的KV块合并去重，输出块索引、有效块数和逐Token可见性掩码（[!14010](https://gitcode.com/cann/ops-nn/pull/14010)）。
  - 算子功能增强：
    - aclnnInplaceIndexFill在原有FP16等数据类型的基础上，新增对INT8、UINT8和DOUBLE的支持（[!14101](https://gitcode.com/cann/ops-nn/pull/14101)）。
    - FusedMatmul支持矩阵乘（MM）或批量矩阵乘（BMM）与ReLU激活函数融合计算（[!14658](https://gitcode.com/cann/ops-nn/pull/14658)）。
<!-- end id9 -->
<!-- npu="950" id10 -->
- Ascend 950PR&950DT系列产品适配与场景支持：
  - 新增算子：
    - UnionSparseGen，面向MiniMax稀疏注意力（MSA）推理前处理，将同一请求内相邻Query选中的KV块合并去重，输出块索引、有效块数和逐Token可见性掩码（[!14010](https://gitcode.com/cann/ops-nn/pull/14010)）。
  - 算子功能增强：
    - QuantBatchMatmulV4伪量化TCG A8W4适配Blaze（[!9840](https://gitcode.com/cann/ops-nn/pull/9840)）。
    - BatchNormGradV3在Ascend 950上支持推理模式（is_training=false）按output_mask融合计算dx、dweight、dbias，替代小算子组合（[!19448](https://gitcode.com/cann/ops-nn/pull/19448)）。
  - 性能优化：
    - Foreach系列算子Ascend 950性能优化：新增或迁移RegBase平坦实现、采用误差补偿0-ULP模式并优化长尾小张量与标量列表批量处理（[!15869](https://gitcode.com/cann/ops-nn/pull/15869)、[!17466](https://gitcode.com/cann/ops-nn/pull/17466)）。
<!-- end id10 -->
<!-- end id69 -->
<!-- npu="950,A3,910b" id70 -->
#### ops-transformer库
<!-- npu="A3,910b" id11 -->
- Atlas A2系列产品和Atlas A3系列产品适配与场景支持：
  - 新增算子：
    - MsaIndexScore，支持对MiniMax稀疏注意力（MSA）中的稀疏块进行重要性评分（[!9503](https://gitcode.com/cann/ops-transformer/pull/9503)）。
    - text_gated_residual算子，融合分组RMSNorm、低秩down/SiLU/up、sigmoid 混合和可选inject，输出mixed（[!15380](https://gitcode.com/cann/ops-transformer/pull/15380)）。
    - text_gated_residual_grad算子，根据混合输出和注入输出的上游梯度，以及前向保存的张量，计算输入x和权重wDown、wUp、wGate、gamma 的梯度。（[!15084](https://gitcode.com/cann/ops-transformer/pull/15084)）。
    - CompressorGrad，Compressor算子的反向，计算输入X、权重W_KV/W_Gate与位置编码Ape的梯度（[!13295](https://gitcode.com/cann/ops-transformer/pull/13295)）。
    - SparseFlashMlaSoftmaxL1Norm，计算SparseFlashMla注意力的Softmax L1Norm结果，支持Compressed Attention及Sparse Compressed Attention场景（[!16141](https://gitcode.com/cann/ops-transformer/pull/16141)）。
  - 算子功能增强：
    - RecurrentKda面向解码和多Token预测（MTP）场景，在短序列递归前向计算中支持变长输入和MTP状态槽位复用（[!10250](https://gitcode.com/cann/ops-transformer/pull/10250)）。
    - FlashAttentionScore算子支持dk != dv，解决算子在dk和dv不等长时由于未pad出现精度问题（[!11562](https://gitcode.com/cann/ops-transformer/pull/11562)）。
    - MlaPrologV3在W8A8C8量化场景下支持`rope_head_dim=0`、`nope_head_dim=256`的组合（[!14225](https://gitcode.com/cann/ops-transformer/pull/14225)）。
    - GenericBlockSparseAttention算子规格扩展（[!14513](https://gitcode.com/cann/ops-transformer/pull/14513)）。
    - GenericBlockSparseAttention算子支持INT8量化（[!15366](https://gitcode.com/cann/ops-transformer/pull/15366)）。
    - GenericBlockSparseAttention算子支持union模式（[!15473](https://gitcode.com/cann/ops-transformer/pull/15473)）。
    - AttentionUpdate算子支持单个tensor输入和非连续（[!14910](https://gitcode.com/cann/ops-transformer/pull/14910)）。
    - SMLA算子N1支持1~128泛化（[!15654](https://gitcode.com/cann/ops-transformer/pull/15654)）。
    - SFA算子N1支持1~128泛化（[!14777](https://gitcode.com/cann/ops-transformer/pull/14777)）。
    - QuantSparseFlashAttention算子支持1~128泛化（[!14771](https://gitcode.com/cann/ops-transformer/pull/14771)）。
    - MixedQuantSparseFlashMla CSA算子支持A16C8 int8伪量化（[!15357](https://gitcode.com/cann/ops-transformer/pull/15357)）。
    - SparseFlashAttention算子支持rope dim=0/lse/首轴非连续（[!15000](https://gitcode.com/cann/ops-transformer/pull/15000)）。
    - GMM 多tensor场景支持专家数泛化至1024（[!15870](https://gitcode.com/cann/ops-transformer/pull/15870)）。
    - SparseFlashMla支持TopkIndex=2051（[!15876](https://gitcode.com/cann/ops-transformer/pull/15876)）。
    - SMLA算子支持CSA cmpRatio=1/2（[!12160](https://gitcode.com/cann/ops-transformer/pull/12160)）。
    - QuantSparseFlashAttention算子支持rope dim=0/lse/首轴非连续（[!15894](https://gitcode.com/cann/ops-transformer/pull/15894)）。
    - SFAG算子N1支持1~128泛化（[!15974](https://gitcode.com/cann/ops-transformer/pull/15974)）。
    - SparseLightningIndexerGradKLLoss算子N1支持1~128泛化（[!15852](https://gitcode.com/cann/ops-transformer/pull/15852)）。
    - SparseFlashMlaGrad算子支持TopkIndex=2051（[!14136](https://gitcode.com/cann/ops-transformer/pull/14136)）。
    - GenericBlockSparseAttentionGrad算子新增QSA语义，支持q_gather_kv和尾轴必选逻辑（[!14124](https://gitcode.com/cann/ops-transformer/pull/14124)）。
  - 性能优化：
    - FlashAttentionScore算子长序列性能优化（[!14125](https://gitcode.com/cann/ops-transformer/pull/14125)）。
    - FusedInferAttentionScore算子BSND场景性能优化（[!15037](https://gitcode.com/cann/ops-transformer/pull/15037)）（[!15591](https://gitcode.com/cann/ops-transformer/pull/15591)）（[!17034](https://gitcode.com/cann/ops-transformer/pull/17034)）
    - QuantSparseFlashAttention算子性能优化（[!14771](https://gitcode.com/cann/ops-transformer/pull/14771)）。
<!-- end id11 -->
<!-- npu="950" id12 -->
- Ascend 950PR&950DT系列产品适配与场景支持：
  - 新增算子：
    - KdaInputProj，融合Recurrent KDA推理前处理中的Q、K、V、beta、gate和g投影计算（[!12074](https://gitcode.com/cann/ops-transformer/pull/12074)、[!12082](https://gitcode.com/cann/ops-transformer/pull/12082)、[!12099](https://gitcode.com/cann/ops-transformer/pull/12099)）。
    - text_gated_residual算子，融合分组RMSNorm、低秩down/SiLU/up、sigmoid 混合和可选inject，输出mixed（[!15380](https://gitcode.com/cann/ops-transformer/pull/15380)）。
    - text_gated_residual_grad算子，根据混合输出和注入输出的上游梯度，以及前向保存的张量，计算输入x和权重wDown、wUp、wGate、gamma 的梯度。（[!15084](https://gitcode.com/cann/ops-transformer/pull/15084)）。
  - 算子功能增强：
    - RecurrentKda面向解码和多Token预测（MTP）场景，在短序列递归前向计算中支持变长输入和MTP状态槽位复用（[!10250](https://gitcode.com/cann/ops-transformer/pull/10250)）。
    - GenericBlockSparseAttention算子规格扩展（[!14151](https://gitcode.com/cann/ops-transformer/pull/14151)）。
    - GenericBlockSparseAttention算子支持MXFP4量化（[!15775](https://gitcode.com/cann/ops-transformer/pull/15775)）。
    - GenericBlockSparseAttention算子支持MXFP8量化（[!15673](https://gitcode.com/cann/ops-transformer/pull/15673)）。
    - GenericBlockSparseAttention算子支持A8C4量化（[!15959](https://gitcode.com/cann/ops-transformer/pull/15959)）。
    - GenericBlockSparseAttention算子支持union模式（[!15473](https://gitcode.com/cann/ops-transformer/pull/15473)）。
    - BlockSparseAttention算子支持HIFP8量化（[!12829](https://gitcode.com/cann/ops-transformer/pull/12829)）。
    - BlockSparseAttention算子支持MXFP8量化（[!12238](https://gitcode.com/cann/ops-transformer/pull/12238)）。
    - AttentionUpdate算子支持单个tensor输入和非连续（[!14910](https://gitcode.com/cann/ops-transformer/pull/14910)）。
    - mrope算子mrope_section属性支持[8,12,12][16,16,16,16]，cachemode支持0和1（[!15228](https://gitcode.com/cann/ops-transformer/pull/15228)）。
    - GenericBlockSparseAttentionGrad算子支持确定性计算（[!16039](https://gitcode.com/cann/ops-transformer/pull/16039)）。
    - GenericBlockSparseAttentionGrad算子新增QSA语义，支持q_gather_kv和尾轴必选逻辑（[!14124](https://gitcode.com/cann/ops-transformer/pull/14124)）。
    - BlockSparseAttentionGrad算子支持HiF8量化（[!15653](https://gitcode.com/cann/ops-transformer/pull/15653)）。
    - BlockSparseAttentionGrad算子支持确定性计算（[!11715](https://gitcode.com/cann/ops-transformer/pull/11715)）。
  - 性能优化：
    - GenericBlockSparseAttention算子FP8性能优化（[!15776](https://gitcode.com/cann/ops-transformer/pull/15776)）。
<!-- end id12 -->
<!-- end id70 -->

<!-- npu="950,A3,910b" id80 -->
### 领域加速库
<!-- npu="950,A3,910b" id81 -->
#### Ascend Signal Processing Boost加速库
<!-- npu="950" id83 -->
- Ascend 950PR&950DT系列产品适配与场景支持：
  - 性能优化：
    - FFT 2D C2C通用短维GEMM路径融合流水性能优化（[!239](https://gitcode.com/cann/sip/pull/239)）。
    - FFT 2D C2R/R2C通用2次幂路径及MIX等路径场景性能优化（[!332](https://gitcode.com/cann/sip/pull/332)、[!274](https://gitcode.com/cann/sip/pull/274)、[!230](https://gitcode.com/cann/sip/pull/230)）。
<!-- end id83 -->
<!-- end id81 -->
<!-- end id80 -->

<!-- npu="950,A3,910b" id71 -->
### 图引擎
<!-- npu="950,A3,910b" id54 -->
#### 图模式

- 新增支持输入拷贝与计算Overlap，避免静态图下同步拷贝浪费前序计算覆盖H2D的时间窗口，提升输入多场景的整体性能（[!5187](https://gitcode.com/cann/ge/pull/5187)、[!5228](https://gitcode.com/cann/ge/pull/5228)）。
- 新增支持OM2离线模型格式，编译期生成模型专属C++加载执行代码并打包为可解压查看的ZIP，结构透明可读、加载更快、依赖更小，且沿用aclmdl接口（[!819](https://gitcode.com/cann/ge/pull/819)、[!4974](https://gitcode.com/cann/ge/pull/4974)）。
- 新增支持自动融合ATC离线场景输入动态shape，编译期产出主执行体与兜底执行体并写入同一OM，运行期按guard命中安全选路，未命中时无感回退（[!5748](https://gitcode.com/cann/ge/pull/5748)、[!5859](https://gitcode.com/cann/ge/pull/5859)）。
<!-- end id54 -->
<!-- npu="950" id55 -->
#### 自动融合

- 新增支持VV融合能力增强，支持Gather与Norm类算子融合及多gather水平融合（[!2329](https://gitcode.com/cann/graph-autofusion/pull/2329)、[!3030](https://gitcode.com/cann/graph-autofusion/pull/3030)）。
- 新增支持CV融合能力增强，Inductor+tf路径支持MatMul输出n轴broadcast融合（动静态）与m轴全载融合（静态shape），tf路径支持动态shape CV融合，Inductor支持gmm+relu融合（[!4065](https://gitcode.com/Ascend/torchair/pull/4065)、[!2842](https://gitcode.com/cann/graph-autofusion/pull/2842)、[!2779](https://gitcode.com/cann/graph-autofusion/pull/2779)）。
- 新增支持编译性能和调度性能优化，Inductor路径VV融合launch方式与<<<>>>解耦，CV场景支持改用rtlaunch（[!2509](https://gitcode.com/cann/graph-autofusion/pull/2509)、[!2591](https://gitcode.com/cann/graph-autofusion/pull/2591)）。
<!-- end id55 -->
<!-- end id71 -->
<!-- npu="950" id25 -->
### 算子编程

#### 关键特性

<!-- npu="950" id13 -->
- C API：
  - <term>Ascend 950PR&950DT系列产品</term>新增`asc_lock`和`asc_unlock`接口（[!5216](https://gitcode.com/cann/asc-devkit/pull/5216)），并补全部分接口及接口支持的数据类型（[!5168](https://gitcode.com/cann/asc-devkit/pull/5168)）。
<!-- end id13 -->
- Tensor API：
  - 新增conv2D功能（[!4239](https://gitcode.com/cann/asc-devkit/pull/4239)）。
<!-- npu="950" id14 -->
- SuperKernel：
  - 支持<term>Ascend 950PR&950DT系列产品</term>npugraph_ex路径的SuperKernel功能（[!430](https://gitcode.com/cann/graph-autofusion/pull/430)）。
<!-- end id14 -->
- 基础API：
  - Ascend C支持SIMD VF内FIFO方式的dump、printf和assert（[!4829](https://gitcode.com/cann/asc-devkit/pull/4829)）。
- SIMT API：
  - 优化API精度，支持subnormal（[!6028](https://gitcode.com/cann/asc-devkit/pull/6028)）。
- 通信API：
  - 新增AIN接口，提供基于对称window的Put/Get/Signal/Flush等单边通信及barrier同步能力（[!59](https://gitcode.com/cann/asc-comm/pull/59)）。
#### 样例更新

- C API样例：
  - 新增8个搬运场景样例、19个单指令reg样例、7个矩阵计算样例、2个doublebuffer优化样例和1个融合算子最佳实践样例（[!5346](https://gitcode.com/cann/asc-devkit/pull/5346)）。
- Tensor API样例：
  - 新增卷积样例，配套conv2D功能（[!4316](https://gitcode.com/cann/asc-devkit/pull/4316)）。
- 通信API样例：
  - 新增AIN的basic_ring样例，演示多卡环形场景下AIV Kernel通过AIN接口调用Put/Get进行点对点单边通信（[!80](https://gitcode.com/cann/asc-comm/pull/80)）。
<!-- end id25 -->
<!-- npu="950,A3,910b" id72 -->
### PyPTO
<!-- npu="950" id15 -->
#### 支持Ascend 950PR&950DT系列产品上使用PyPTO Pro开发算子

- 新增PyPTO Pro融合算子开发接口：
  - 泛化支持量化、非量化场景的Cube侧Tile粒度的矩阵的搬运、计算（[!5399](https://gitcode.com/cann/pypto/pull/5399)、[!5439](https://gitcode.com/cann/pypto/pull/5439)）。

- 新增PyPTO Pro易用性提升：
  - 支持自动核内同步（[!4725](https://gitcode.com/cann/pypto/pull/4725)、[!6209](https://gitcode.com/cann/pypto/pull/6209)）。

- 新增PyPTO Pro算子网络接入能力：
  - 支持eager模式直调（[!4695](https://gitcode.com/cann/pypto/pull/4695)）。
<!-- end id15 -->
<!-- npu="950,A3,910b" id26 -->
#### PyPTO Tensor编程方式持续完善

- 新增功能支持：
  - IR重构，`@pypto.frontend.jit` 已默认切换为新IR（[!5152](https://gitcode.com/cann/pypto/pull/5152)）。
- 性能优化：
  <!-- npu="950" id20 -->
  - TopK API在<term>Ascend 950PR&950DT系列产品</term>上的RadixSelect算法路径优化，通过缩减指令数提升排序性能（[!5239](https://gitcode.com/cann/pypto/pull/5239)）。
  <!-- end id20 -->
<!-- end id26 -->
<!-- end id72 -->
<!-- npu="950,A3,910b" id27 -->
### 运行时

<!-- npu="950" id90 -->
- <term>Ascend 950PR&950DT系列产品</term>在机密计算模式下支持Host与Device之间的双向数据加密传输。该特性支持UB互联，CTR模式下可通过预生成密钥流降低加解密开销（[#1039](https://gitcode.com/cann/runtime/issues/1039)）。
<!-- end id90 -->
- <term>Atlas A2系列产品</term>、<term>Atlas A3系列产品</term>和<term>Ascend 950PR系列产品</term>支持跨进程快照管理。在同一台Linux主机上，外部工具可通过PID锁定和解锁目标进程，备份和恢复其Device资源，并查询快照状态和快照线程ID（[!6205](https://gitcode.com/cann/runtime/pull/6205)）。
<!-- end id27 -->
<!-- npu="950,A3,910b" id73 -->
### 通信库
<!-- npu="950" id16 -->
#### 集合通信

- <term>Ascend 950PR&950DT系列产品</term>支持在experimental目录扩展自定义算法，提升生态扩展易用性([!2734](https://gitcode.com/cann/hccl/pull/2734))。
<!-- end id16 -->

#### HIXL单边通信
<!-- npu="950" id28 -->
- HIXL新增UB_RTP传输协议支持，用于昇腾950平台NPU之间的数据传输([!612](https://gitcode.com/cann/hixl/pull/612)、[!818](https://gitcode.com/cann/hixl/pull/818))。
<!-- end id28 -->

### PTO虚拟指令集
<!-- npu="950,A3,910b" id35 -->
- 基础Vector&Cube指令：
   <!-- npu="950" id56 -->
  - 新增支持64位数据类型（[!1711](https://gitcode.com/cann/pto-isa/pull/1711)、[!1585](https://gitcode.com/cann/pto-isa/pull/1585)、[!1428](https://gitcode.com/cann/pto-isa/pull/1428)）。
  <!-- end id56 -->
  <!-- npu="950,A3,910b" id57 -->
  - TMOV/TEXTRACT/TINSERT新增支持布局格式转换（[!1450](https://gitcode.com/cann/pto-isa/pull/1450)、[!1459](https://gitcode.com/cann/pto-isa/pull/1459)、[!1718](https://gitcode.com/cann/pto-isa/pull/1718)）。
  - TPUSH/TPOP新增奇数切分（[!1380](https://gitcode.com/cann/pto-isa/pull/1380)）。
  <!-- end id57 -->
<!-- end id35 -->
- 通信类指令：
  <!-- npu="950" id58 -->
  - TPUT_ASYNC、TGET_ASYNC增加A5基于1825网卡的跨机RDMA通信能力（[!1374](https://gitcode.com/cann/pto-isa/pull/1374)）。
  <!-- end id58 -->
  <!-- npu="950,A3,910b" id59 -->
  - 新增TPUT_ASYNC_NOTIFY指令（[!1516](https://gitcode.com/cann/pto-isa/pull/1516)）。
  <!-- end id59 -->
<!-- npu="A3,910b" id60 -->
- CostModel仿真：接入A2A3全量耗时PTO ISA指令性能预测，实现cycles 90%+预测准确度（[!1674](https://gitcode.com/cann/pto-isa/pull/1674)）。
<!-- end id60 -->
<!-- npu="950,A3,910b,910,310p,310b" id61 -->
- CPU-SIM：随NPU同步新增CPU仿真指令。
<!-- end id61 -->
<!-- end id73 -->
<!-- npu="950,A3,910b" id75 -->
### 调试与分析工具
<!-- npu="950,A3,910b" id36 -->
- Profiling自动分析Skill优化：统一多流分析报告模板，补充单Rank通信耗时展示，并增强性能指标输入校验，提升Profiling自动分析结果的完整性、准确性和Agent使用体验（[!868](https://gitcode.com/cann/oam-tools/pull/868)、[!1179](https://gitcode.com/cann/oam-tools/pull/1179)、[!1248](https://gitcode.com/cann/oam-tools/pull/1248)）。
- Profiling数据采集性能优化：支持Host侧批量上报addinfo，优化Report无锁队列和批次快路径，降低满缓冲场景下的业务线程阻塞；Device Profiling库移除AICPU附加信息背景线程，减少中间缓存和线程调度开销；同时优化ProfReportAdditionalInfo定长数据的清零与拷贝路径，降低Profiling上报开销（[!5573](https://gitcode.com/cann/runtime/pull/5573)、[!5962](https://gitcode.com/cann/runtime/pull/5962)、[!6107](https://gitcode.com/cann/runtime/pull/6107)、[!6330](https://gitcode.com/cann/runtime/pull/6330)、[!7810](https://gitcode.com/cann/runtime/pull/7810)、[!7912](https://gitcode.com/cann/runtime/pull/7912)）。
<!-- end id36 -->
### 维测能力
<!-- npu="950,A3,910b" id37 -->
- msaicerr能力和Agent数据亲和能力增强：增强shape sample、format port和tilingKey等关键信息解析能力，补充错误定位日志和report路径诊断信息，并完善动态workspace处理，提升msaicerr对复杂AICore Error场景的分析能力以及诊断数据的结构化程度和Agent可读性（[!728](https://gitcode.com/cann/oam-tools/pull/728)、[!967](https://gitcode.com/cann/oam-tools/pull/967)、[!1169](https://gitcode.com/cann/oam-tools/pull/1169)、[!1185](https://gitcode.com/cann/oam-tools/pull/1185)、[!1254](https://gitcode.com/cann/oam-tools/pull/1254)）。
- adump功能增强：支持PCIe Through内存算子Dump、超大Tensor打印和落盘，完善多卡场景设备识别、Host/Device地址处理及异常Dump链路，修复RTS DataDump卡死、拷贝线程和缓冲区分配问题，提升adump在大数据量、多卡及异常场景下的可用性和稳定性（[!6010](https://gitcode.com/cann/runtime/pull/6010)、[!6098](https://gitcode.com/cann/runtime/pull/6098)、[!6879](https://gitcode.com/cann/runtime/pull/6879)、[!7470](https://gitcode.com/cann/runtime/pull/7470)、[!7681](https://gitcode.com/cann/runtime/pull/7681)、[!7702](https://gitcode.com/cann/runtime/pull/7702)）。
<!-- end id37 -->
<!-- end id75 -->
<!-- npu="950,A3,910b,910,310p,310b" id38 -->
## 删除和废弃特性

### 说明

- 删除特性为当前版本已删除的特性。
- 废弃特性为当前版本标记为废弃的特性，未来版本即将下线的特性。
- 本节中的${install_path}请替换为CANN软件安装路径。

### 算子编程

#### C API

- 废弃所有以`_sync`结尾的同步接口（[!5789](https://gitcode.com/cann/asc-devkit/pull/5789)）。
- 废弃v1～v4接口，并提供对应的替代接口（[!3710](https://gitcode.com/cann/asc-devkit/pull/3710)）。
- 废弃`asc_get_block_num`和`asc_get_block_idx`接口，指引用户使用编译器关键字（[!5216](https://gitcode.com/cann/asc-devkit/pull/5216)）。

#### SIMT API

- 废弃asc/include/simt_api/cpp目录，该目录下的接口均为C++风格的试验性接口。指引用户使用asc/include/simt_api目录下对应的C风格接口（[!8680](https://gitcode.com/cann/asc-devkit/pull/8680)）。

#### 通用语法

- 不兼容变更

  自CANN 9.2.0起，在 Ascend 950PR 和 Ascend 950DT 系列产品的 SIMD 及 SIMD 与 SIMT 混合编程场景中，Device 侧 `constexpr` 函数调用的子函数必须标记为 `constexpr` 或 `__callee__`，否则编译器将产生告警，后续版本将升级为编译报错。相关代码写法请参考[《constexpr 函数的调用约束》](https://gitcode.com/cann/asc-devkit/blob/9.3.0/docs/zh/guide/technical_appendix/cpp_standard_support/cpp_language_restrictions/general_restrictions.md#constexpr%E5%87%BD%E6%95%B0%E7%9A%84%E8%B0%83%E7%94%A8%E7%BA%A6%E6%9D%9F)。

### 运行时

**以下目录、文件和接口等在CANN 9.3.0中被标记为废弃，计划在2027.12.30之后的版本删除。**

| 废弃的目录、文件和接口 | 替换的目录、文件和接口 |
| ---------------------- | ---------------------- |
| `ACL_EVENT_EXTERNAL`宏 | 调用aclrtCreateEventExWithFlag接口创建Event时，将flag设为`ACL_EVENT_SYNC`。在图捕获时，使用aclrtRecordEventWithFlag（`ACL_EVENT_RECORD_EXTERNAL`）记录Event，或使用aclrtStreamWaitEventWithFlag（`ACL_EVENT_WAIT_EXTERNAL`）等待Event。 |

**以下目录、文件和接口等在CANN 9.2.0中被标记为废弃，计划在2027.9.30之后的版本删除。**

| 废弃的目录、文件和接口          | 替换的目录、文件和接口                                                    |
| ------------------------------- | ------------------------------------------------------------------------- |
| aclrtGetVersion                 | aclsysGetVersionNum或aclsysGetVersionStr                                  |
| aclrtMemcpyAsyncWithCondition   | aclrtMemcpyAsync                                                          |
| aclrtSetExceptionInfoCallback   | aclrtExceptionInfoCallbackRegister和aclrtExceptionInfoCallbackUnregister  |

**以下目录、文件和接口等在CANN 9.1.0中被标记为废弃，计划在2027.6.30之后的版本删除。**

| 废弃的目录、文件和接口   | 替换的目录、文件和接口 |
| ------------------------ | ---------------------- |
| include/driver目录头文件 | pkg_inc/driver目录     |

**以下目录、文件和接口等在CANN 8.5.0中被标记为废弃，计划在2026.12.30之后的版本删除。**

| 废弃的目录、文件和接口                                       | 替换的目录、文件和接口                                       |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| ${install_path}/ascend-toolkit/latest/runtime/include/acl    | ${install_path}/cann/include/acl                             |
| ${install_path}/ascend-toolkit/latest/runtime/include/aclnn  | ${install_path}/cann/include/aclnn                           |
| ${install_path}/ascend-toolkit/latest/runtime/include/graph  | ${install_path}/cann/include/graph                           |
| ${install_path}/cann/pkg_inc/runtime/runtime目录下的所有头文件将下线 | 后续不提供相关功能                                           |
| rtGetC2cCtrlAddr接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_ffts.h中废弃 | 使用${install_path}/cann/include/acl/aclrt.h中的aclrtGetHardwareSyncAddr接口替换 |
| rtFftsTaskLaunch和rtFftsTaskLaunchWithFlag接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_ffts.h中废弃 | 后续不提供相关功能                                           |
| rtBindHostPid、rtUnbindHostPid、rtProfSetProSwitch、rtQueryProcessHostPid、rtGetDeviceIdByGeModelIdx、rtGetExceptionRegInfo、rtGetMaxModelNum、rtLabelGoto、rtLabelGotoEx、rtProfilerConfig、rtProfilerInit、rtProfilerTrace、rtProfilingCommandHandle、rtProfRegisterCtrlCallback、rtSetDeviceIdByGeModelIdx、rtSetExceptCallback、rtSetMsprofReporterCallback、rtSetProfDirEx、rtUnsetDeviceIdByGeModelIdx接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃 | 后续不提供相关功能                                           |
| rtGetBinaryDeviceBaseAddr接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃 | 使用${install_path}/cann/include/acl/aclrt.h中的aclrtBinaryGetDevAddress接口替换 |
| rtGetTaskIdAndStreamID接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃 | 使用${install_path}/cann/include/acl/aclrt.h中的aclrtGetThreadLastTaskId和aclrtStreamGetId接口替换 |
| rtLabelCreate、rtLabelCreateEx、rtLabelCreateExV2、rtLabelCreateV2接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃 | 使用${install_path}/cann/include/acl/aclrt.h中的aclrtCreateLabel接口替换 |
| rtLabelListCpy接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃 | 使用${install_path}/cann/include/acl/aclrt.h中的aclrtCreateLabelList和aclrtDestroyLabelList接口替换 |
| rtLabelSet接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃 | 使用${install_path}/cann/include/acl/aclrt.h中的aclrtSetLabel接口替换 |
| rtLabelSwitchByIndex接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃 | 使用${install_path}/cann/include/acl/aclrt.h中的aclrtSwitchLabelByIndex接口替换 |
| rtProfilerTraceEx接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃 | 使用${install_path}/cann/include/acl/aclrt.h中的aclrtProfTrace接口替换 |
| rtRegDeviceStateCallbackEx接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃 | 使用${install_path}/cann/include/acl/aclrt.h中的aclrtRegDeviceStateCallback接口替换 |
| rtRegTaskFailCallbackByModule接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃 | 使用${install_path}/cann/include/acl/aclrt.h中的aclrtExceptionInfoCallbackRegister  aclrtExceptionInfoCallbackUnregister接口替换 |
| rtSetIpcMemorySuperPodPid接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃 | 使用${install_path}/cann/include/acl/aclrt.h中aclrtIpcMemImportPidInterServer接口替换 |
| rtSetIpcNotifySuperPodPid接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃 | 使用${install_path}/cann/include/acl/aclrt.h中的aclrtNotifySetImportPidInterServer接口替换 |
| rtSetTaskAbortCallBack接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃 | 使用${install_path}/cann/include/acl/aclrt.h中的aclrtSetTaskAbortCallBack接口替换 |
| rtSetTaskFailCallback接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃 | 使用${install_path}/cann/include/acl/aclrt.h中的aclrtExceptionInfoCallbackRegister  aclrtExceptionInfoCallbackUnregister接口替换 |
| rtStreamGetMode接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃 | 使用${install_path}/cann/include/acl/aclrt.h中的aclrtGetStreamAttribute接口替换 |
| rtStreamSetMode接口从${install_path}/ascend-toolkit/latest/toolkit/include/experiment/runtime/runtime/rt_base.h中废弃 | 使用${install_path}/cann/include/acl/aclrt.h中的aclrtSetStreamFailureMode和aclrtSetStreamOverflowSwitch接口替换 |
| aclsysGetCANNVersion接口从${install_path}/ascend-toolkit/latest/include/acl/acl.h中废弃 | 使用${install_path}/cann/include/acl/acl.h中的aclsysGetVersionStr和aclsysGetVersionNum接口替换 |
| libascendcl.so从${install_path}/ascend-toolkit/latest/lib64中废弃 | 使用${install_path}/cann/lib64中的libacl_rt.so、libacl_mdl.so、libacl_op_executor.so库文件替换 |
<!-- npu="950" id17 -->
### 图引擎

**以下目录、文件和接口等在CANN 8.5.0中被标记为废弃，计划在2026.12.30之后的版本删除。**

| 废弃的目录                                                   | 替换的目录                                                 |
| ------------------------------------------------------------ | ---------------------------------------------------------- |
| ${install_path}/ascend-toolkit/latest/runtime/include/graph  | ${install_path}/cann/include/graph                         |
| ${install_path}/ascend-toolkit/latest/compiler/python/func2graph | ${install_path}/cann/x86_64-linux/python目录下的func2graph |

自Ascend 950PR&950DT系列产品开始，aclblas和aclop接口不推荐使用，后续版本将逐步废弃，建议迁移至对应的aclnn算子接口。
<!-- end id17 -->
### 算子库

- **不兼容变更**：
  - kth_value、median和nan_median算子的实现与注册配置由ops-math迁移至ops-nn，使用相关算子需配套升级ops-nn组件（[!5809](https://gitcode.com/cann/ops-math/pull/5809)、[!10728](https://gitcode.com/cann/ops-nn/pull/10728)），这些算子从`ops_proto_math.h`和`es_math`目录迁移到`ops_proto_nn.h`和`es_nn`目录。
  - RoiPooling算子由ops-cv迁移至ops-nn，使用相关算子需配套升级ops-nn组件，避免升级后原型定义冲突（[!1442](https://gitcode.com/cann/ops-cv/pull/1442)、[!9609](https://gitcode.com/cann/ops-nn/pull/9609)），这些算子从`ops_proto_cv.h`和`es_cv`目录迁移到`ops_proto_nn.h`和`es_nn`目录。

**以下目录、文件和接口等在CANN 9.0.0中被标记为废弃，将在2027.3.30之后的版本删除**

| 废弃的目录、文件和接口                                       | 替换的目录、文件和接口                           |
| ------------------------------------------------------------ | ------------------------------------------------ |
| aclnnGroupedMatMulAllReduce接口                              | aclnnMatmulAllReduce                             |
| aclnnGroupedMatmul、aclnnGroupedMatmulV2、aclnnGroupedMatmulV3、aclnnGroupedMatmulV4接口 | aclnnGroupedMatmulV5                             |
| aclnnFusedInferAttentionScore、aclnnFusedInferAttentionScoreV2、aclnnFusedInferAttentionScoreV3接口 | aclnnFusedInferAttentionScoreV4                  |
| aclnnIncreFlashAttention、aclnnIncreFlashAttentionV2、aclnnIncreFlashAttentionV3接口 | aclnnIncreFlashAttentionV4                       |
| aclnnPromptFlashAttention、aclnnPromptFlashAttentionV2接口   | aclnnPromptFlashAttentionV3                      |
| aclnnMlaProlog、aclnnMlaPrologV2WeightNz接口                 | aclnnMlaPrologV3WeightNz                         |
| aclnnMatmulAllReduceAddRmsNorm接口                           | aclnnMatmulAllReduce和aclnnAddRmsNorm            |
| aclnnQuantMatmulAllReduceAddRmsNorm接口                      | aclnnQuantMatmulAllReduceV2和aclnnAddRmsNorm     |
| aclnnWeightQuantMatmulAllReduceAddRmsNorm接口废弃            | aclnnWeightQuantMatmulAllReduce和aclnnAddRmsNorm |
| aclnnInplaceQuantMatmulAllReduceAddRmsNorm接口               | aclnnQuantMatmulAllReduceV2和aclnnAddRmsNorm     |
| aclnnInplaceMatmulAllReduceAddRmsNorm接口                    | aclnnMatmulAllReduce和aclnnAddRmsNorm            |
| aclnnInplaceWeightQuantMatmulAllReduceAddRmsNorm接口         | aclnnWeightQuantMatmulAllReduce和aclnnAddRmsNorm |

**以下目录、文件和接口等在CANN 8.5.0中被标记为废弃，计划在2026.12.30之后的版本删除。**

其中算子被拆分成了组件包，不同的算子独立组件包均包含多个对应的库和头文件，下表中${ops_project}表示实际的cv、math、nn、transformer和legacy。

| 废弃的目录、文件和接口                                       | 替换的目录、文件和接口                                       |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| ${install_path}/ascend-toolkit/latest/opp/built-in/op_proto/inc/*.h | ${install_path}/cann/opp/built-in/op_graph/inc/\${ops_project}_ops_proto.h |
| ${install_path}/ascend-toolkit/latest/lib64/libopapi.so      | ${install_path}/cann/lib64/libopapi_\${ops_project}.so |
| aclnnGroupedMatMulAllReduce接口                              | aclnnMatmulAllReduce                                                 |
| aclnnWeightQuantBatchMatmul接口                              | aclnnWeightQuantBatchMatmulV3接口                            |
| aclnnQuantMatmul、aclnnQuantMatmulV2、aclnnQuantMatmulV3和aclnnQuantMatmulV4接口 | aclnnQuantMatmulV5接口                                       |
| aclnnGroupedMatmul、aclnnGroupedMatmulV2、aclnnGroupedMatmulV3、aclnnGroupedMatmulV4接口 | aclnnGroupedMatmulV5接口                                     |

### 加速库

**以下目录、文件和接口等在CANN 8.5.0中被标记为废弃，将在2026.12.30之后的版本删除**

如下算子IR废弃使用的DVPP加速功能：Crop、CropAndResize、DecodeAndCropJpeg、DecodeJpeg、PadV3D、Resize、ResizeV2、ResizeBicubic、ResizeBilinearV2、ResizeNearestNeighborV2、ReverseV2、WarpPerspective、WarpAffineV2、AdjustContrast、AdjustHue、AdjustSaturation。

| 废弃的目录、文件和接口                                       | 替换的目录、文件和接口      |
| ------------------------------------------------------------ | --------------------------- |
| AdjustBrightness算子IR将从${install_path}/ascend-toolkit/latest/opp/built-in/op_proto/inc/image.h中废弃 | acldvppAdjustBrightness接口 |
| AdjustBrightnessV2算子IR将从${install_path}/ascend-toolkit/latest/opp/built-in/op_proto/inc/image.h中废弃 | acldvppAdjustBrightness接口 |
| AdjustContrastWithMean算子IR将从${install_path}/ascend-toolkit/latest/opp/built-in/op_proto/inc/image.h中废弃 | acldvppAdjustContrast接口   |
| AdjustSaturationV2算子IR将从${install_path}/ascend-toolkit/latest/opp/built-in/op_proto/inc/image.h中废弃 | acldvppAdjustSaturation接口 |
| GaussianBlur算子IR将从${install_path}/ascend-toolkit/latest/opp/built-in/op_proto/inc/image.h中废弃 | acldvppGaussianBlur接口     |
| ImgCrop算子IR将从${install_path}/ascend-toolkit/latest/opp/built-in/op_proto/inc/image.h中废弃 | acldvppCrop接口             |
| RgbToGrayscale算子IR将从${install_path}/ascend-toolkit/latest/opp/built-in/op_proto/inc/image.h中废弃 | acldvppRgbToGrayscale接口   |
| Rotate算子IR将从${install_path}/ascend-toolkit/latest/opp/built-in/op_proto/inc/image.h中废弃 | acldvppRotate接口           |
| CropAndResizeV2算子IR将从${install_path}/ascend-toolkit/latest/opp/built-in/op_proto/inc/image_ops.h中废弃 | acldvppCropAndResize接口    |
| ImgToTensor算子IR将从${install_path}/ascend-toolkit/latest/opp/built-in/op_proto/inc/image_ops.h中废弃 | acldvppImgToTensor接口      |
| NormalizeV2算子IR将从${install_path}/ascend-toolkit/latest/opp/built-in/op_proto/inc/image_ops.h中废弃 | acldvppNormalize接口        |

### 调试与分析工具

**以下目录、文件和接口等在CANN 8.5.0中被标记为废弃，将在2026.12.30之后的版本删除**

| 废弃的目录、文件和接口                                       | 替换的目录、文件和接口                                       |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| 将Profiling头文件aprof_pub.h、prof_api.h、prof_common.h从${install_path}/ascend-toolkit/latest/include/experiment/msprof/toolchain路径下废弃 | Profiling头文件aprof_pub.h、prof_api.h、prof_common.h存放路径变更为${install_path}/cann/pkg_inc/profiling |

### AMCT模型压缩工具

**以下目录、文件和接口等在CANN 9.3.0及之后的版本删除**

| 废弃的目录、文件和接口                                       | 替换的目录、文件和接口                                       |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| AMCT(Caffe) | NA |
| AMCT(Tensorflow) | NA |
| AMCT(Tensorflow,Ascend) | NA |

### 维测能力

**以下目录、文件和接口等在CANN 8.5.0中被标记为废弃，将在2026.12.30之后的版本删除**

| 废弃的目录、文件和接口                                       | 替换的目录、文件和接口                                       |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| Error Manager头文件${install_path}/ascend-toolkit/latest/include/experiment/metadef/common/util/error_manager/error_manager.h | Error Manager头文件${install_path}/cann/include/base/err_msg.h |
| ${install_path}/ascend-toolkit/latest/include/experiment/metadef/common/util/error_manager/error_manager.h中的REPORT_INNER_ERROR和REPORT_CALL_ERROR接口 | REPORT_INNER_ERR_MSG接口                                     |
| REPORT_INPUT_ERROR、REPORT_ENV_ERROR接口                     | REPORT_PREDEFINED_ERR_MSG接口                                |
| 日志头文件${install_path}/ascend-toolkit/latest/include/toolchain/slog.h | 日志头文件${install_path}/cann/pkg_inc/base/dlog_pub.h       |
| 日志头文件${install_path}/ascend-toolkit/latest/include/base/alog_pub.h | 日志头文件${install_path}/cann/pkg_inc/base/dlog_pub.h       |
| ${install_path}/ascend-toolkit/latest/include/base/alog_pub.h中的AlogCheckDebugLevel接口 | ${install_path}/cann/pkg_inc/base/dlog_pub.h中的CheckLogLevel接口 |
| ${install_path}/ascend-toolkit/latest/include/base/alog_pub.h中的AlogRecord接口 | ${install_path}/cann/pkg_inc/base/dlog_pub.h中的DlogRecord接口或封装的dlog_error、dlog_warn等宏 |

**以下目录、文件和接口等在CANN 9.3.0中被标记为废弃，将在2027.9.30之后的版本删除**

| 废弃的目录、文件和接口                                       | 替换的目录、文件和接口                                       |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| ASCEND_SLOG_PRINT_TO_STDOUT环境变量 | ASCEND_LOG_PRINT_TO_STDOUT环境变量 |
<!-- end id38 -->
<!-- npu="950,A3,910b" id76 -->


## 已知问题

问题一：相同的卡数在跨超集合通信2MB~33MB小包场景下，Ascend 950PR&950DT系列产品相比Atlas A3系列产品AllToAll算子性能存在劣化
【引入版本】CANN 9.2.0
【缺陷影响】跨超场景，AllToAll算子小包性能非最优
【规避方案】不涉及

问题二：多线程调用aclrtSetDeviceFlags接口设置流同步行为模式场景时，若stream超过1024，业务进程会卡住
【引入版本】CANN 9.2.0
【缺陷影响】极端异常场景，出现概率极低
【规避方案】业务侧Kill进程即可

## 已修复问题

以下问题在9.3.0版本修复：
<!-- npu="950,A3,910b" id18 -->
- 修复Atlas A2系列产品、Atlas A3系列产品和Ascend 950PR&950DT系列产品NPU MM算子通过GE aclnn fallback回调执行场景下的HF32属性未正确传递至底层导致性能不达预期的问题。
<!-- end id18 -->
<!-- npu="A3,910b" id39 -->
- 修复Atlas A2系列产品和Atlas A3系列产品RMSNorm算子在输入shape超过int32最大值有精度误差的问题。
- 修复Atlas A2系列产品和Atlas A3系列产品matmul算子融合通路转为matmulv2场景下的_deterministic_level属性未继承导致后续节点属性丢失的问题。
- 修复Atlas A2系列产品和Atlas A3系列产品matmul算子Host端性能劣化场景下的FSDP通信与计算细粒度流水受阻导致模型整体性能下降的问题。
- 修复FAG算子在EOD场景下存在偶现清空pad不完整的问题。
<!-- end id39 -->
<!-- npu="A3" id40 -->
- 修复Atlas A3系列产品aclgraph aicpu展开HCCL主流和capture主流为同一条stream时，orderStream图规则校验失败的问题。
- 修复Atlas A3系列产品AllGatherRingConcurrentDirect算法在大集群规模场景下，主从流任务下发死锁的问题。
<!-- end id40 -->
<!-- npu="A3,910b" id41 -->
- 修复Atlas A2系列产品和Atlas A3系列产品导入非主线版本环境变量时RingMLAOperation接口demo运行失败问题。
- 修复Atlas A2系列产品和Atlas A3系列产品torch_npu.npu_format_cast接口format和shape不匹配的场景下，从拦截fallback到aclop的问题。
- （**不兼容变更**）修复Atlas A2系列产品和Atlas A3系列产品SparseFlashMLA算子torch接口参数默认值错误的问题（ori_mask_mode、cmp_mask_mode、ori_win_left、ori_win_right）。
<!-- end id41 -->
<!-- npu="950" id42 -->
- 修复Ascend 950PR&950DT系列产品同一个卡同一个进程下，前一次创建成功的通信域ranksize比接下来要创建子通信域的ranksize小的时候导致子通信域创建失败问题。
<!-- end id42 -->
<!-- end id76 -->
<!-- npu="950,A3,910b,910,310p,310b" id77 -->
## 文档变更说明

### 编程语言
<!-- npu="950,A3,910b,910,310p,310b" id43 -->
#### Ascend C算子开发

- 补充L2 Cache切分优化说明（[!5418](https://gitcode.com/cann/asc-devkit/pull/5418)）。
- 新增NPU架构版本3510新特性使用说明（[!5265](https://gitcode.com/cann/asc-devkit/pull/5265)）。
- “Aclnn算子工程化开发”章节进行优化调整，增加推荐阅读路径、快速入门等内容（[!3929](https://gitcode.com/cann/asc-devkit/pull/3929)）。
<!-- end id43 -->
<!-- npu="950,A3,910b" id44 -->
#### PyPTO算子开发

新增支持PyPTO Pro开发模式，支持面向Tile操作的Tile编程模型（[!4999](https://gitcode.com/cann/pypto/pull/4999)）。
<!-- end id44 -->
<!-- npu="950,A3,910b,910,310p,310b" id45 -->
#### 图开发

- “自定义算子入图”章节进行特性调整和目录结构调整。
- 优化“AutoFuse自动融合”章节：
  - 调整目录结构，新增“快速入门”、“启用AutoFuse”章节，环境变量的详细说明移至“附录”章节。
  - “启用AutoFuse”章节分两条路径分别介绍自动融合的开启模式，新增Inductor路径下的融合开启方式。
<!-- end id45 -->
<!-- npu="950,A3,910b" id46 -->
### 编译器

#### PTOAS

新增《PTOAS》文档，详细信息请见[PTOAS](https://www.hiascend.com/document/detail/zh/CANNCommunityEdition/920/compiler/ptoas/overview/what_is_ptoas.md)。
<!-- end id46 -->
<!-- npu="950,A3,910b,910,310p" id47 -->
### 通信库

#### HCCL集合通信库

优化三个故障案例：“建链超时”、“notify_wait超时”和“通信域建联超时问题背景”章节（[!2782](https://gitcode.com/cann/hccl/pull/2782)）。
<!-- end id47 -->
### API参考
<!-- npu="950,A3,910b,910,310p,310b" id19 -->
#### Ascend C API

- “C API”章节重构Ascend 950PR&950DT系列产品资料，细化目录结构和优化资料内部结构，完善接口功能说明、调用示例和约束说明（[!5266](https://gitcode.com/cann/asc-devkit/pull/5266)）。
- “Tensor API”章节完善cube_compute_load/store、layout_structure、data_move、tensor_structure等资料（[!5134](https://gitcode.com/cann/asc-devkit/pull/5134)）。
- 优化“SIMT API”章节：
  - 补充UB复用排布规则说明（[!6077](https://gitcode.com/cann/asc-devkit/pull/6077)）。
  - 数学库接口更新精度说明（[!6047](https://gitcode.com/cann/asc-devkit/pull/6047)）。
  - 协作组增加grid_group、thread_group说明（[!4795](https://gitcode.com/cann/asc-devkit/pull/4795)、[!5651](https://gitcode.com/cann/asc-devkit/pull/5651)）。
  - 新增“SIMT指令理论性能汇总”章节（[!5543](https://gitcode.com/cann/asc-devkit/pull/5543)）。
  - 新增整型转换函数（[!5170](https://gitcode.com/cann/asc-devkit/pull/5170)）。
  - 新增SIMT编程场景使用的编译选项（[!5035](https://gitcode.com/cann/asc-devkit/pull/5035)）。
- 新增“CheckOpResSufficient”章节（[!5766](https://gitcode.com/cann/asc-devkit/pull/5766)）。
<!-- end id19 -->
<!-- npu="950,A3,910b" id48 -->
#### PyPTO API

新增PyPTO Pro API章节（[!4991](https://gitcode.com/cann/pypto/pull/4991)）。
<!-- end id48 -->
<!-- npu="950,A3,910b,910,310p,310b" id49 -->
#### 算子库API

《算子库》手册“算子库 > 算子接口（torch_extension）”新增“NN类接口”章节。
<!-- end id49 -->

### 调试与分析工具
<!-- npu="950,A3,910b,910,310p,310b" id50 -->
#### 性能调优工具

- 目录结构调整，以采集工具为粒度平铺章节。
- Ascend PyTorch调优工具、MindSpore调优工具、使用TensorFlow框架接口采集性能数据、使用acl Python接口采集性能数据章节调整至各自源文档发布，《性能调优工具》手册在简介中保留跳转链接。
<!-- end id50 -->
<!-- npu="950,A3,910b,910,310p,310b" id51 -->
#### 内存分析工具

- 新增显存OOM分析项，发生OOM时dump最新和最大内存块信息。
- 支持采集进程显存曲线和整卡显存曲线。
- 新增Host内存泄漏检测功能资料。
<!-- end id51 -->
<!-- npu="950,A3,910b,910,310p,310b" id52 -->
#### AMCT模型压缩工具

新增[AMCT（acl）](https://www.hiascend.com/document/detail/zh/CANNCommunityEdition/920/devaids/amct/atlasamct_16_0301.html)场景下的量化特性以及接口说明。
<!-- end id52 -->
<!-- end id77 -->
<!-- npu="950,A3,910b,910,310p,310b" id53 -->
## 开源软件声明

开源软件声明请查看[开源软件声明](https://www.hiascend.com/document/detail/zh/CANNCommunityEdition/920/maintenref/refdoc/refer003.html)。

## 漏洞修补列表

版本开源及第三方软件漏洞修复情况详见[漏洞修补列表](https://www.hiascend.com/document/detail/zh/CANNCommunityEdition/920/maintenref/refdoc/refer002.html)。

## 病毒扫描报告

病毒扫描报告请查看[病毒扫描报告](https://www.hiascend.com/document/detail/zh/CANNCommunityEdition/920/maintenref/refdoc/refer004.html)。
<!-- end id53 -->
