# Training Guide

## Quick Start Training

### 1. Generate Synthetic Dataset

```bash
python scripts/train_stress_detector.py \
    --num_scenarios 100 \
    --samples_per_scenario 10 \
    --data_dir datasets/training
```

This will:
- Simulate 100 different driving scenarios
- Generate 1,000 total training samples
- Create train/val/test splits (70/15/15)
- Save to `datasets/training/`

**Dataset Size**: ~500MB for 1,000 samples

### 2. Train Stress Detection Model

```bash
python scripts/train_stress_detector.py \
    --data_dir datasets/training \
    --output_dir checkpoints/stress_detector \
    --batch_size 32 \
    --epochs 100 \
    --learning_rate 1e-4
```

Training will:
- Take ~2-4 hours on GPU (24-48 hours on CPU)
- Save checkpoints after each epoch
- Keep best model based on validation loss
- Output metrics to terminal

**Expected Performance**:
- Validation Loss: 0.15-0.25
- MAE: 0.08-0.12
- Accuracy: 85-92%

### 3. Evaluate Model

```bash
python scripts/evaluate_model.py \
    --model_path checkpoints/stress_detector/best_model.pt \
    --test_data datasets/training/test
```

## Advanced Training

### Multi-GPU Training

```bash
python -m torch.distributed.launch \
    --nproc_per_node=4 \
    scripts/train_stress_detector.py \
    --batch_size 128 \
    --epochs 100
```

### Custom Dataset

1. Prepare data in format:
```
datasets/custom/
├── train/
│   ├── sample_000000/
│   │   ├── facial_frame.npy
│   │   ├── audio_segment.npy
│   │   ├── head_pose.npy
│   │   ├── gaze_vector.npy
│   │   └── metadata.json
│   └── ...
├── val/
└── test/
```

2. Train with custom data:
```bash
python scripts/train_stress_detector.py \
    --data_dir datasets/custom
```

### Transfer Learning

```bash
python scripts/train_stress_detector.py \
    --pretrained checkpoints/previous_run/best_model.pt \
    --learning_rate 1e-5  # Lower learning rate for fine-tuning
```

### Hyperparameter Tuning

Edit `configs/training_config.yaml`:

```yaml
training:
  batch_size: 64
  learning_rate: 5e-5
  weight_decay: 1e-4
  epochs: 200
  
model:
  hidden_dim: 512
  fusion_type: "attention"  # Try different fusion
```

Then train:
```bash
python scripts/train_stress_detector.py --config configs/training_config.yaml
```

## Monitoring Training

### TensorBoard

```bash
# Start training with tensorboard logging
python scripts/train_stress_detector.py --log_dir logs

# View dashboard
tensorboard --logdir logs
# Open http://localhost:6006
```

### Metrics to Monitor

- **Training Loss**: Should decrease smoothly
- **Validation Loss**: Should decrease, watch for overfitting
- **MAE**: Mean Absolute Error in stress level
- **Accuracy**: Classification accuracy at threshold

## Model Optimization

### Quantization

```bash
python scripts/quantize_model.py \
    --model_path checkpoints/stress_detector/best_model.pt \
    --output_path checkpoints/stress_detector/quantized_model.pt
```

Reduces model size from ~500MB to ~200MB with minimal accuracy loss.

### Pruning

```bash
python scripts/prune_model.py \
    --model_path checkpoints/stress_detector/best_model.pt \
    --pruning_rate 0.3
```

Removes 30% of weights for faster inference.

## Troubleshooting

### Training is Slow

- Check GPU usage: `nvidia-smi`
- Increase batch size (if VRAM available)
- Reduce number of workers: `--num_workers 0`

### High Validation Loss

- Increase training data size
- Increase epochs
- Reduce learning rate (1e-5)
- Check for data distribution issues

### Out of Memory

- Reduce batch size
- Reduce hidden_dim in config
- Use gradient accumulation: `--accumulation_steps 2`

### Model Not Converging

- Try different fusion type: "attention" or "gating"
- Increase warmup steps
- Use learning rate scheduler

## Next Steps

1. [Inference Guide](INFERENCE.md) - Run real-time inference
2. [Simulation Guide](SIMULATION.md) - Test in simulation
3. [Deployment Guide](DEPLOYMENT.md) - Deploy to vehicle
