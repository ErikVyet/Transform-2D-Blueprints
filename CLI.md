**Create VENV:** & "C:\Program Files\Python311\python.exe" -m venv .venv

**Use VENV:** .\\.venv\Scripts\Activate.ps1

**Deactivate VENV:** deactivate

**Train:** yolo detect train model=yolo11s.pt data=dataset/data.yaml epochs=80 imgsz=640 batch=4 workers=0 cache=False device=0

**Resume:** yolo detect train resume model="runs/detect/train3/weights/last.pt" workers=0 cache=False batch=4 device=0
