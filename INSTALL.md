# Installation Guide

## System Requirements

- **Python**: 3.10+
- **GPU**: CUDA 11.8+ (optional, for faster training)
- **Storage**: 10GB+ for training data and models
- **RAM**: 8GB minimum (16GB recommended)

## Quick Start

### 1. Clone and Setup

```bash
cd automotive-driver-ai-proto
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Install Optional Dependencies

For GPU support:
```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
```

For demo video generation:
```bash
pip install -e ".[demo]"
```

### 3. Verify Installation

```bash
python -c "import torch; print(f'PyTorch version: {torch.__version__}'); print(f'CUDA available: {torch.cuda.is_available()}')"
```

## Development Setup

### Install Dev Dependencies

```bash
pip install -e ".[dev]"
```

### Run Tests

```bash
pytest tests/ -v
```

### Format Code

```bash
black automotive_driver_ai/
isort automotive_driver_ai/
```

## Integration with Simulation Platforms

### NVIDIA DRIVE Sim

1. Download from [NVIDIA Developer Portal](https://developer.nvidia.com/drive/simulation)
2. Install following official documentation
3. Export environment variable:
   ```bash
   export NVIDIA_DRIVE_SIM_PATH=/path/to/drive-sim
   ```

### AWS SimSpace Weaver

1. Set up AWS account and EC2 instances
2. Install AWS CLI:
   ```bash
   pip install awscli
   ```
3. Configure credentials:
   ```bash
   aws configure
   ```

## Troubleshooting

### CUDA Out of Memory

If you encounter memory errors during training:
```bash
# Reduce batch size in config
python scripts/train_stress_detector.py --batch_size 16
```

### Missing Dependencies

Reinstall all dependencies:
```bash
pip install --upgrade -r requirements.txt
```

### Slow Training

For CPU-only training, reduce dataset size:
```bash
python scripts/train_stress_detector.py --num_scenarios 10 --samples_per_scenario 5
```

## Docker Setup (Optional)

```bash
# Build image
docker build -t automotive-ai-proto .

# Run container
docker run --gpus all -it automotive-ai-proto /bin/bash

# Or with volume mount
docker run --gpus all -v $(pwd):/workspace -it automotive-ai-proto /bin/bash
```

## Next Steps

1. [Training Guide](TRAINING.md) - Train your stress detection model
2. [Simulation Guide](SIMULATION.md) - Run simulation scenarios
3. [Demo Guide](DEMO.md) - Generate PoC videos
