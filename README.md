# YOLOv5 Weed Detection Model

This repository contains:
- YOLOv5 source code
- Trained model weights (best.pt)
- Weed detection dataset in YOLO format

## Classes
- Lantana
- Parthenium
- Snake Weed
- Siam Weed

## How to Use
1. Clone this repo  
   `git clone https://github.com/tehreemnoor/YOLOv5-Weed-Detection-Model.git`  
   `cd YOLOv5-Weed-Detection-Model`

2. Install dependencies:  
   `pip install -r requirements.txt`

3. Run detection:  
   `python detect.py --weights best.pt --source path/to/images`

4. Train on your own data:  
   `python train.py --img 640 --batch 16 --epochs 50 --data dataset/data.yaml --weights yolov5s.pt`

