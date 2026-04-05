# Dual-Modal Pedestrian Detection & Distance Estimation
# Leveraging YOLOv11 and DepthAnythingV2 on the LLVIP Dataset
 # 📌 Project Overview
This repository implements a robust pedestrian detection and localization pipeline capable of operating in both Infrared (IR) and Visible (RGB) spectrums. By utilizing the synchronized LLVIP dataset, the system ensures reliable identification in low-light and high-clutter urban environments.
Key FeaturesDual-Modal Detection: Specialized models for both 512x512 Infrared and 1280x720 Visible streams.
Cross-Modal Transfer Learning: Initialized the Visible spectrum model using weights from a pre-trained Infrared "Expert" model to accelerate convergence (achieving 0.228 mAP50 in the first epoch).
Monocular Depth Estimation: Integrated DepthAnythingV2 to estimate real-time distance metrics from single-camera feeds.
Coordinate Alignment: Custom preprocessing scripts to handle resolution mismatches between IR and RGB labels ($y$-coordinate "Lifting" transformation).

