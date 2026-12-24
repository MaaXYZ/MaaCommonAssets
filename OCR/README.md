
# OCR

Awesome multilingual OCR toolkits based on PaddlePaddle (practical ultra lightweight OCR system, support 80+ languages recognition, provide data annotation and synthesis tools, support training and deployment among server, mobile, embedded and IoT devices)  

<https://github.com/PaddlePaddle/PaddleOCR>

## command

### det v6

```bash
paddle2onnx --model_dir . --model_filename inference.json --params_filename inference.pdiparams --save_file det.onnx --opset_version 16 --enable_verbose True
```

### det v5

```bash
paddle2onnx --model_dir . --model_filename inference.json --params_filename inference.pdiparams --save_file det.onnx --opset_version 16 --enable_verbose True
```

### det v3/v4

```bash
paddle2onnx --model_dir . --model_filename inference.pdmodel --params_filename inference.pdiparams --save_file det_unopt.onnx --opset_version 16 --enable_dev_version True --enable_onnx_checker True --deploy_backend onnxruntime
```

```bash
python -m paddle2onnx.optimize --input_model det_unopt.onnx --output_model det.onnx
```

### rec v6

```bash
paddle2onnx --model_dir . --model_filename inference.json --params_filename inference.pdiparams --save_file rec.onnx --opset_version 16 --enable_verbose True
```

### rec v5

```bash
paddle2onnx --model_dir . --model_filename inference.json --params_filename inference.pdiparams --save_file rec.onnx --opset_version 16 --enable_verbose True
```

### rec v3/v4

```bash
paddle2onnx --model_dir . --model_filename inference.pdmodel --params_filename inference.pdiparams --save_file rec_unopt.onnx --opset_version 16 --enable_dev_version True --enable_onnx_checker True --deploy_backend onnxruntime
```

```bash
python -m paddle2onnx.optimize --input_model rec_unopt.onnx --output_model rec.onnx
```

## ncnn

仓库内的 `*-ncnn` 模型使用 `pnnx 20260112` 从对应 ONNX 模型转换（配合 MaaDeps 锁定的 `NCNN 20260113`），权重为 FP32（`fp16=0`），动态输入尺寸推导参数参考 [nihui/ncnn-android-ppocrv5](https://github.com/nihui/ncnn-android-ppocrv5)：

### det

```bash
pnnx det.onnx inputshape=[1,3,320,320] inputshape2=[1,3,256,256] fp16=0 ncnnparam=det.ncnn.param ncnnbin=det.ncnn.bin
```

### rec

```bash
pnnx rec.onnx inputshape=[1,3,48,160] inputshape2=[1,3,48,256] fp16=0 ncnnparam=rec.ncnn.param ncnnbin=rec.ncnn.bin
```

### 说明

- `pnnx` 需传入两组不同尺寸以保留动态维度（`det` 为 `[N, 3, H, W]`，`rec` 为 `[N, 3, 48, W]`）。
- `pnnx` 会生成 `*.pnnx.*`、`*_ncnn.py` 等中间文件，建议在临时目录执行，仅保留 `*.ncnn.{param,bin}` 到目标 `*-ncnn` 目录。
- 将源目录的 `keys.txt` 原样复制到对应 `*-ncnn` 目录。
- `ppocr_v4/en_us` 无独立检测模型，`ppocr_v4/en_us-ncnn` 直接复用 `ppocr_v4/zh_cn-ncnn` 的 `det.ncnn.{param,bin}`。
