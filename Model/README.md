# MODELING
To use the model first make sure you have installed the neccessary packages in installations.txt & imported ultralytics YOLO
`from ultralytics import YOLO`
Next, follow these steps to import the trained model:  
1. Define Project path: `project = Path.cwd() `
2. Define Path to Weights: `weights_path = project.parent / "Model" / "runs" / "detect" / "plate_detector" / "weights" / "best.pt" `
3. Define Model `model = YOLO(str(weights_path))`  
  
  
Note that model training can take some time, so DO NOT RUN model-training.ipynb unless you wish to retrain the model (which can take quite some time)
