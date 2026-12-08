# Omni-S 领域词典

## 统一字段表

根据《Omni-S_平台数据与统一字段表_简版.xlsx》的「统一字段表」整理。

| 字段名 | 含义 | 关键填写规则 |
| --- | --- | --- |
| `sample_id` | 样本编号 | 为每个样本分配独立编号。FOV 编号仅用于标识视野。 |
| `platform` | 数据采集平台 | 填写实际平台名称，如 Stereo-seq、Xenium、CosMx、MERSCOPE 或 Visium HD。 |
| `pipeline_version` | 分析软件版本 | 记录生成数据的分析软件版本，如 SAW、AtoMx SIP 或 Space Ranger 的版本。文件格式和 Panel 版本另记。 |
| `object_id` | 当前观测对象的编号 | 与 `sample_id`、`data_level` 组合后须唯一。按粒度取编号，如 Xenium 分子用 `transcript_id`、Visium HD Bin 用 `barcode`。网格编号有重复时加入尺度信息。MERSCOPE 分子应生成内部记录编号，其 `transcript_id` 对应 codebook 靶标。 |
| `data_level` | 当前数据的实际粒度 | 按输出填写，如 `Transcript`、`Cell`、`Nucleus`、`Bin`、`FOV` 或分层边界。Bin 和 Spot 各自保留原有粒度。 |
| `gene_id` | 基因或特征标识 | 使用基因表、特征表或 codebook 中的稳定标识，缺少稳定标识时留空。区分基因、对照等特征类别。 |
| `gene_name` | 基因或靶标名称 | 取平台记录的基因名或靶标名，区分真实基因、对照探针和 Blank。 |
| `expression_count` | 基因表达计数 | 填写整数原始计数，并用 `count_type` 标明口径。归一化值和细胞类型比例另记。 |
| `count_type` | 表达计数的统计口径 | 区分 MID、UMI、RNA 检测数及支持 reads 数。Xenium 细胞矩阵记录达到 Q20 且已分配的检测数。 |
| `x` | 当前对象的横坐标 | 按粒度填写分子位置、细胞中心或 Bin 中心的横坐标。局部与全局坐标分别记录。Visium HD 全分辨率图像坐标取 `pxl_col_in_fullres`。 |
| `y` | 当前对象的纵坐标 | 与 `x` 使用同一套坐标。Visium HD 全分辨率图像坐标取 `pxl_row_in_fullres`。 |
| `z` | 真实物理高度 | 仅在有物理位置依据时填写，同时记录单位。例如 Xenium 分子用 `z_location`（`μm`）。缺少依据时留空。 |
| `z_index` | 图像层或采集层的索引 | 填写整数层号，例如 CosMx 的 `z`、MERSCOPE 分子的 `global_z` 或边界的 `ZIndex`。缺少层号时留空。只有具备可靠的层号到物理位置的映射时，才能换算为 `z`。 |
| `coordinate_unit` | 坐标数值的单位 | 逐套标明实际单位，如 `μm`、`pixel`、`chip_grid` 或 `grid_index`。保留网格单位，物理换算依据另记。 |
| `coordinate_system` | 坐标所属的参考系 | 标明坐标相对于哪里，如 FOV 局部系、样本或实验区域全局系、芯片网格系、全分辨率组织图像系。同为 `pixel` 的坐标也可能分属不同参考系。叠加前统一参考系与单位。 |
| `cell_id` | 细胞自身的编号，或分子所属细胞的编号 | 细胞级记录可与 `object_id` 相同。分子级记录保留各自的 `object_id`，同一细胞下的分子可共享 `cell_id`。CosMx 可用切片、FOV 和细胞号组成唯一编号。仅有 Bin 或 Spot、未分割细胞或分子未分配到细胞时留空。 |
| `image_path` | 组织或荧光图像的位置 | 有图像时填写文件或目录路径，并注明图像通道及对应样本。 |
| `cell_boundary` | 细胞边界或分割结果的位置 | 填写边界或分割结果的路径，注明多边形（polygon）或掩膜（Mask）。只有中心坐标时留空。 |
| `cell_type` | 细胞类型标签 | 填写已完成的细胞类型注释并标明来源。仅有聚类编号或缺少注释时留空。 |
