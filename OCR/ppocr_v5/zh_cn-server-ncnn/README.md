# PP-OCRv5 zh_cn-server（NCNN）

本目录暂不提供 [PP-OCRv5 zh_cn-server](../zh_cn-server/) 的 NCNN 模型。

经实测，`PP-OCRv5_server` 转换为 NCNN 后存在严重的性能下降与内存膨胀现象，因此已移除对应模型文件，不建议作为 NCNN 后端模型使用。

如需使用 `zh_cn-server`，请直接使用 ONNX 版本（[zh_cn-server](../zh_cn-server/)）；如需使用 NCNN 后端，请选用移动版 [zh_cn-ncnn](../zh_cn-ncnn/) 或其他已提供的 NCNN 模型。
