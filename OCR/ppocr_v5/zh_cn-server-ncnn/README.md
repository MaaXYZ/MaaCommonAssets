# PP-OCRv5 zh_cn-server（NCNN）

本目录用于存放 [PP-OCRv5 zh_cn-server](../zh_cn-server/) 的 NCNN 版本。使用 pnnx 20260112 从 ONNX 转换，以配合 MaaDeps 锁定的 NCNN 20260113，权重采用 FP32，支持动态输入宽度。

| 用途 | 文件 |
| --- | --- |
| 文本检测 | `det.ncnn.param`、`det.ncnn.bin` |
| 文本识别 | `rec.ncnn.param`、`rec.ncnn.bin` |
| 识别字典 | `keys.txt` |

字典复制自 [zh_cn-server/keys.txt](../zh_cn-server/keys.txt)。更新识别模型时，需核对字典内容和字符顺序。
