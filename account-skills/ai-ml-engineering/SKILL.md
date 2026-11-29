---
name: "ai-ml-engineering"
description: "Use when building an end-to-end ML system: data pipeline, model selection and training, evaluation, hyperparameter tuning, compression, serving an inference API and monitoring drift."
---

# AI/ML Engineering

Adapted from Awesome Grok Skills' AI/ML agent (MIT). Work through the pipeline in order; each stage has an exit check.

## 1. Problem framing
Define the prediction target, the decision it drives, the success metric tied to business value, and a **baseline** (heuristic or simple model). Check whether ML is needed at all, or whether an LLM API call / rules would do.

## 2. Data pipeline
- Ingest, validate schema and ranges (pandera / Great Expectations), deduplicate, handle missing values.
- Split **before** any fitting: train/validation/test; time-based splits for temporal data; group splits to prevent entity leakage.
- Put preprocessing in a pipeline (scikit-learn `Pipeline`/`ColumnTransformer`, or a torch `Dataset`) so it's fit on train only and reused at inference.
- Exit: no leakage, documented feature list, reproducible data version.

## 3. Model selection
- Tabular: gradient boosting (LightGBM/XGBoost/CatBoost) usually wins; linear/logistic as baseline.
- Vision: fine-tune pretrained backbones (timm, torchvision); NLP: fine-tune or use pretrained transformers / embeddings; consider LLM prompting for low-data tasks.
- Time series: seasonal naive baseline → statistical (ETS/ARIMA, Prophet) → gradient boosting with lag features → deep models only if justified.

## 4. Training & tuning
- Fix seeds; log params, metrics and artifacts (MLflow or Weights & Biases).
- Cross-validate; tune with Optuna (early stopping, pruning) on validation folds only.
- Handle class imbalance with class weights or threshold tuning rather than blind oversampling.

## 5. Evaluation
- Metrics fit for purpose: ROC-AUC/PR-AUC, F1 at chosen threshold, calibration for probabilities; MAE/RMSE/MAPE for regression and forecasts.
- Evaluate once on the held-out test set. Slice by key segments to spot fairness and robustness gaps. Compare against the baseline.

## 6. Optimization for deployment
Quantization (int8), pruning, distillation, ONNX export / ONNX Runtime or TensorRT. Measure accuracy loss vs. latency gain.

## 7. Serving
- FastAPI (or BentoML/Triton) with Pydantic input validation, a `/health` endpoint, model version in responses, batching for throughput.
- Load the model once at startup; same preprocessing as training; containerize.

## 8. Monitoring
Track latency, error rate, input feature drift (PSI/KS tests, Evidently), prediction distribution, and real-world outcome metrics when labels arrive. Define retraining triggers and keep a rollback path to the previous model.

## Best practices
Version data, code and models together • start simple • reproducibility over cleverness • document model cards (intended use, limits, evaluation slices) • never train on test data.