 *Overview*

This project leverages YOLOv11 for glacier segmentation and integrates geospatial time series analysis to monitor glacier area changes over time. The goal is to combine deep learning–based object detection with GIS-based temporal analysis to better understand the rate of glacier retreat and its environmental implications.

 *Objectives*

Develop a YOLOv11-based segmentation model for detecting and classifying glaciers from satellite imagery.

Perform time series analysis using shapefiles to measure glacier area variation over multiple years.

Combine computer vision and geospatial analytics to enhance climate research capabilities.

*Methodology*
1. Data Collection & Preprocessing

Satellite Images collected from sources such as NASA Earth Observatory & Google Earth Engine.

Annotation & Dataset Preparation using Roboflow for bounding boxes and segmentation masks.

Applied data augmentation (rotation, contrast, noise addition) to improve model robustness.

2. YOLOv11 Model Implementation

Fine-tuned YOLOv11 on the custom glacier dataset.

Used transfer learning for faster convergence.

Evaluated performance using mAP, IoU, and Dice Coefficient metrics.

3. Geospatial Time Series Analysis

Processed shapefiles and raster data using GeoPandas, Rasterio, and Shapely.

Computed area changes across different time intervals.

Generated temporal plots visualizing glacier retreat trends.

*Tech Stack*
Category	Tools / Libraries
Deep Learning	YOLOv11, PyTorch, Roboflow
Geospatial Analysis	GeoPandas, Rasterio, Shapely, Fiona
Data Visualization	Matplotlib, Seaborn
Environment	Python 3.10+, Jupyter Notebook

*Results*

Successfully segmented glaciers with high accuracy and minimal false positives.

Generated area change plots indicating progressive glacier retreat across years.

Demonstrated potential of AI-assisted geospatial monitoring for climate research.
