# Avocado Detector (YOLOv8n ONNX) — GitHub Pages Template

This is a minimal site that runs your YOLOv8 **Nano** avocado model **in the browser** on iPhone/Android using **ONNX Runtime Web**. No server required.

## 0) Export your model to ONNX (in Colab)
```python
from ultralytics import YOLO
BEST = "/content/drive/MyDrive/yolo-avocado/runs/avocado-yolov8n/weights/best.pt"
YOLO(BEST).export(format="onnx", imgsz=640, opset=12, simplify=True)
# download the produced best.onnx
```

## 1) Put your model file
Place your exported `best.onnx` into `assets/` so the path is:
```
assets/best.onnx
```

> Keep it under **100 MB** (GitHub Pages does **not** serve Git LFS files). YOLOv8n ONNX is typically < 20 MB.

## 2) Create a GitHub repo
- New repository (public is fine for Pages).
- Upload all files from this folder (including `index.html`, `assets/best.onnx`).
- Commit to the `main` branch.

## 3) Enable GitHub Pages
- Go to **Settings → Pages**.
- Source: **Deploy from a branch**.
- Branch: `main` (root). Click **Save**.
- Your site URL will be shown, e.g. `https://<username>.github.io/<repo>/`.

## 4) Open on your iPhone
- Use Safari/Chrome with HTTPS (Pages is HTTPS).
- Tap **Start camera** and allow camera permission.
- You should see boxes and confidences drawn on the video.

## Tips
- If you update `best.onnx`, bump the query string in `index.html` to break cache, e.g.
  ```html
  const MODEL_URL = './assets/best.onnx?v=2';
  ```
- Lower input to `INPUT_SIZE = 416` for higher FPS; raise to 640/768 for more accuracy.
- If performance is low, it may be using WASM fallback; newer iOS can run WebGPU.
- If you see a 404 for the model, check the path and that the file is actually uploaded in `assets/`.
- If your model has multiple classes, update `CLASS_NAMES` in `index.html` accordingly.

Enjoy!
