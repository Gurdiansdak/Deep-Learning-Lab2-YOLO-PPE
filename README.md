# Lab 2 – Construction Site PPE Detection Using YOLO11n

## Project Overview

This laboratory assignment demonstrates the application of deep learning and object detection for construction site safety monitoring.

The system uses a fine-tuned YOLO11n model to detect Personal Protective Equipment (PPE) and potential safety violations in construction site images.

## Objectives

- Apply YOLO11n for object detection.
- Fine-tune a pretrained model on a PPE dataset.
- Compare baseline and fine-tuned model performance.
- Evaluate the model using standard object detection metrics.
- Export the trained model to ONNX format.
- Deploy an interactive web application.

## Technologies Used

- Python
- PyTorch
- Ultralytics YOLO11n
- Google Colab
- OpenCV
- NumPy
- Pandas
- ONNX
- ONNX Runtime Web
- HTML, CSS and JavaScript
- Hugging Face Spaces

## Object Classes

The model detects 12 object classes:

- helmet
- gloves
- vest
- boots
- goggles
- Person
- no_helmet
- no_goggle
- no_gloves
- no_boots
- forklift
- no_vest

## Model Performance

The fine-tuned model achieved the following results on the test dataset:

| Metric | Result |
|---|---:|
| Precision | 88.19% |
| Recall | 67.73% |
| mAP@0.5 | 75.20% |
| F1-score | 76.62% |
| Object classes | 12 |
| Model parameters (fused) | 2,599,724 |
| ONNX model size | 10.18 MB |

## Model Architecture

The project uses YOLO11n, a lightweight deep learning architecture designed for efficient object detection.

The model processes images with an input resolution of 640 × 640 pixels.

## ONNX Export and Validation

The trained PyTorch model was successfully exported to ONNX format.

- Input shape: (1, 3, 640, 640)
- Output shape: (1, 16, 8400)
- Maximum output difference: 0.0013427734
- Mean output difference: 0.000008838176
- ONNX validation: PASSED

The exported model enables inference directly in a web browser.

## Live Application

[Open PPE Detection Web Application](https://huggingface.co/spaces/Guardiansdak/yolo-ppe-detection)

The application allows users to:

- Upload construction site images.
- Adjust the confidence threshold.
- Detect workers and protective equipment.
- Identify potential PPE violations.
- Display bounding boxes and confidence scores.
- View detection statistics and inference time.
- Download annotated images.

## Repository Structure

| File or Folder | Description |
|---|---|
| Lab_02_YOLO_PPE_Detection.ipynb | Complete laboratory notebook |
| best.pt | Trained PyTorch model |
| best.onnx | Exported ONNX model |
| index.html | Web application source code |
| data.yaml | Dataset configuration |
| evaluation_results.csv | Model evaluation metrics |
| model_comparison.csv | Model performance comparison |
| Training_Results/ | Training graphs and results |
| Test_Evaluation/ | Test results and confusion matrices |
| baseline_predictions.png | Baseline model predictions |
| before_after_comparison.png | Model comparison visualization |
| ground_truth_samples.png | Dataset annotation examples |
| PPE_Detection_Result.png | Web application detection example |

## How to Run

### Google Colab

1. Download the Jupyter Notebook from this repository.
2. Open it in Google Colab.
3. Follow the dataset preparation instructions.
4. Execute the notebook cells in order.
5. Review the training and evaluation results.

### Web Application

1. Open the Hugging Face Spaces application.
2. Wait until the model is loaded.
3. Upload a construction site image.
4. Select a confidence threshold.
5. Click Run Detection.
6. Review and download the results.

## Application Testing

The deployed application was tested using:

- Construction site images.
- Different confidence thresholds.
- Images without detectable PPE objects.
- Empty file input.
- Unsupported PDF file selection.
- Annotated image download.

## Limitations

Detection performance depends on image quality, lighting, object size, occlusion and confidence threshold.

The model may produce false positives and false negatives. The absence of detected violations does not guarantee workplace safety.

This application is an educational prototype and requires manual verification.

## Conclusion

This laboratory assignment demonstrates a complete deep learning workflow, including model fine-tuning, evaluation, ONNX export and browser-based deployment.

The results demonstrate the potential of YOLO-based object detection for construction site PPE monitoring.

## Acknowledgements

- Ultralytics YOLO
- ONNX Runtime
- Google Colab
- Hugging Face Spaces

Developed for educational purposes as part of the Deep Learning course.
