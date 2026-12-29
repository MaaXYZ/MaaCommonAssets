# PP-OCRv4 en_us（NCNN）

本目录用于存放 [PP-OCRv4 en_us](../en_us/) 的 NCNN 版本。使用 pnnx 20260112 从 ONNX 转换，以配合 MaaDeps 锁定的 NCNN 20260113，权重采用 FP32，支持动态输入宽度。

| 用途 | 文件 |
| --- | --- |
| 文本检测 | `det.ncnn.param`、`det.ncnn.bin` |
| 文本识别 | `rec.ncnn.param`、`rec.ncnn.bin` |
| 识别字典 | `keys.txt` |

字典复制自 [en_us/keys.txt](../en_us/keys.txt)。更新识别模型时，需核对字典内容和字符顺序。

原英文规格未提供独立检测模型。按[原模型说明](../en_us/README.md)，本目录复用 [PP-OCRv4 中文版](../zh_cn-ncnn/) 的 NCNN 检测模型。
