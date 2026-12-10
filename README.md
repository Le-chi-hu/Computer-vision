  # Computer Vision 電腦視覺

  長庚大學電腦視覺課程的作業、課堂練習與期末專題紀錄。

  ## 目錄結構

  ```
  Computer-vision/
  ├── HW/               # 課程作業
  │   ├── HW2.ipynb
  │   ├── HW3.ipynb
  │   ├── 電腦視覺hw4.ipynb
  │   └── HW5.ipynb
  ├── Practice/         # 課堂練習
  │   ├── PRACTICE1.ipynb
  │   ├── PRACTICE2.ipynb
  │   ├── PRACTICE3.ipynb
  │   ├── PRACTICE4.ipynb
  │   ├── PRACTICE5.ipynb
  │   ├── PRACTICE6.ipynb
  │   └── Practice7/
  └── Final project/    # 期末專題
      └── mask-rcnn-and-medical-transfer-learning-siim-acr.ipynb
  ```

  ## 期末專題

  [胸部 X 光氣胸分割（Jupyter Notebook）](Final%20project/mask-rcnn-and-medical-transfer-learning-siim-acr.ipynb)

  本專題使用 SIIM-ACR 氣胸分割資料集，以 Matterport 的 Mask R-CNN 對 DICOM 胸部 X 光影像執行實例分割。Notebook 使用肺炎偵測模型的預訓練權重進行遷移學習，涵蓋資料平衡、影像增強、分階段訓練、驗證結果視覺化，以及將預測遮罩以 RLE 編碼輸出為競賽提交檔。

  [SIIM-ACR 氣胸分割競賽](https://www.kaggle.com/c/siim-acr-pneumothorax-segmentation) · [Kaggle 預訓練權重來源](https://www.kaggle.com/hmendonca/mask-rcnn-and-coco-transfer-learning-lb-0-155)

  ## 作業內容（HW）

  | 作業 | 主題 | 使用技術 |
  |------|------|----------|
  | HW2 | 影像資料視覺化與分析 | Python、Matplotlib、NumPy |
  | HW3 | 臉部關鍵點偵測（CNN） | PyTorch、CNN、MSE Loss |
  | HW4 | 物件偵測（RetinaNet） | PyTorch、RetinaNet、Oxford-IIIT Pet Dataset |
  | HW5 | 3D 點雲配準（RANSAC + ICP） | Open3D、RANSAC、ICP |

  ## 課堂練習（Practice）

  | 練習 | 主題 | 使用技術 |
  |------|------|----------|
  | Practice 1 | 影像處理多子圖視覺化 | Matplotlib |
  | Practice 2 | 臉部關鍵點偵測（FCN） | PyTorch、FCN、SGD |
  | Practice 3 | 臉部關鍵點偵測（CNN） | PyTorch、CNN、Adam |
  | Practice 4 | 手寫數字識別 + 人臉偵測 | OpenCV、HOG、SVM、Haar Cascade |
  | Practice 5 | Open3D 函式庫介紹 | Open3D |
  | Practice 6 | 3D 點雲表面重構（Ball Pivoting） | Open3D、Ball Pivoting Algorithm |
  | Practice 7 | 多視角 Voxel Carving | Open3D、Voxel Grid |

  ## 環境需求

  ```
  torch
  torchvision
  open3d
  opencv-python
  matplotlib
  numpy
  pandas
  ```
Course assignments, practice notebooks, and the final project from the Computer Vision class at Chang Gung University.

  ## Repository Structure

  ```
  Computer-vision/
  ├── HW/               # Homework assignments
  │   ├── HW2.ipynb
  │   ├── HW3.ipynb
  │   ├── 電腦視覺hw4.ipynb
  │   └── HW5.ipynb
  ├── Practice/         # In-class practice
  │   ├── PRACTICE1.ipynb
  │   ├── PRACTICE2.ipynb
  │   ├── PRACTICE3.ipynb
  │   ├── PRACTICE4.ipynb
  │   ├── PRACTICE5.ipynb
  │   ├── PRACTICE6.ipynb
  │   └── Practice7/
  └── Final project/    # Final project
      └── mask-rcnn-and-medical-transfer-learning-siim-acr.ipynb
  ```

  ## Final Project

  [Pneumothorax Segmentation in Chest X-rays (Jupyter Notebook)](Final%20project/mask-rcnn-and-medical-transfer-learning-siim-acr.ipynb)

  This project uses Matterport's Mask R-CNN to segment pneumothorax in DICOM chest X-rays from the SIIM-ACR dataset. The notebook initializes the model with weights pretrained on pneumonia detection and covers dataset balancing, image augmentation, staged fine-tuning, visualization of validation predictions, and run-length encoding (RLE) of predicted masks for the competition submission.

  [SIIM-ACR Pneumothorax Segmentation competition](https://www.kaggle.com/c/siim-acr-pneumothorax-segmentation) · [Kaggle source for pretrained weights](https://www.kaggle.com/hmendonca/mask-rcnn-and-coco-transfer-learning-lb-0-155)

  ## Homework

  | Assignment | Topic | Technologies |
  |------------|-------|--------------|
  | HW2 | Image Data Visualization & Analysis | Python、Matplotlib、NumPy |
  | HW3 | Facial Keypoint Detection (CNN) | PyTorch、CNN、MSE Loss |
  | HW4 | Object Detection (RetinaNet) | PyTorch、RetinaNet、Oxford-IIIT Pet Dataset |
  | HW5 | 3D Point Cloud Registration (RANSAC + ICP) | Open3D、RANSAC、ICP |

  ## Practice

  | Session | Topic | Technologies |
  |---------|-------|--------------|
  | Practice 1 | Multi-subplot Image Visualization | Matplotlib |
  | Practice 2 | Facial Keypoint Detection (FCN) | PyTorch、FCN、SGD |
  | Practice 3 | Facial Keypoint Detection (CNN) | PyTorch、CNN、Adam |
  | Practice 4 | Handwritten Digit Recognition + Face Detection | OpenCV、HOG、SVM、Haar Cascade |
  | Practice 5 | Introduction to Open3D | Open3D |
  | Practice 6 | 3D Surface Reconstruction (Ball Pivoting) | Open3D、Ball Pivoting Algorithm |
  | Practice 7 | Multi-view Voxel Carving | Open3D、Voxel Grid |

  ## Requirements

  ```
  torch
  torchvision
  open3d
  opencv-python
  matplotlib
  numpy
  pandas
  ```

