# Vision Evaluation Pipeline - Project Plan

## Objective

Develop a benchmarking pipeline to evaluate the performance of computer vision object detection models.

## Inputs

- Ground Truth JSON
- Prediction JSON

## Workflow

1. Read JSON files
2. Parse annotations and predictions
3. Match predictions with ground truth using IoU
4. Compute TP, FP and FN
5. Calculate Precision, Recall and F1 Score
6. Generate Confusion Matrix
7. Calculate Latency and FPS
8. Export Error Log
9. Generate Performance Summary

## Expected Outputs

- Evaluation Metrics
- Confusion Matrix
- Latency Report
- FPS Report
- Error Log (CSV)