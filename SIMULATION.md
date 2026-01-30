# Simulation Guide

## Running Simulations

### Basic Simulation

```bash
python scripts/run_simulation.py \
    --scenario heavy_traffic \
    --duration 300
```

### Available Scenarios

| Scenario | Duration | Base Stress | Use Case |
|----------|----------|------------|----------|
| `idle` | 60s | 0.1 | Low traffic baseline |
| `city_driving` | 120s | 0.3 | Urban congestion |
| `calm_highway` | 180s | 0.2 | Light highway traffic |
| `heavy_traffic` | 150s | 0.6 | High traffic stress |
| `highway_accident` | 90s | 0.8 | Critical stress event |
| `night_driving` | 120s | 0.4 | Low visibility |
| `aggressive_driving` | 100s | 0.7 | Reckless behavior |
| `winter_conditions` | 120s | 0.5 | Snow/ice hazards |
| `road_rage_encounter` | 80s | 0.85 | Extreme stress |
| `congestion` | 180s | 0.65 | Traffic jam |

### With Trained Model

```bash
python scripts/run_simulation.py \
    --scenario highway_accident \
    --duration 300 \
    --model_path checkpoints/stress_detector/best_model.pt
```

## Simulation Output

The simulation logs:
- Real-time stress levels
- Intervention decisions
- Driver state metrics
- Performance statistics

Example output:
```
  [33%] Stress: 65% | Interventions: 5 | Fatigue: 20%
        1. LIGHTING: Reduce visual stress with soft lighting
        2. HVAC: Cool cabin reduces physiological stress response
        3. AUDIO: Calming music reduces stress and anxiety
```

## Agentic AI Decision Making

The simulation demonstrates autonomous decision-making:

1. **Stress Analysis**: Monitor real-time driver metrics
2. **Intervention Planning**: Generate ranked intervention options
3. **Safety Validation**: Ensure interventions are safe
4. **Execution**: Apply approved interventions

### Intervention Types

| Type | Examples | Effect |
|------|----------|--------|
| **Lighting** | Dim cabin, reduce glare | -30% stress |
| **HVAC** | Boost AC, fresh air | -20% stress |
| **Audio** | Calming music, breathing guide | -25% stress |
| **Route** | Scenic bypass, avoid congestion | -40% stress |
| **Break** | Rest suggestions | -60% stress |

## Customizing Scenarios

Edit `configs/training_config.yaml`:

```yaml
data_generation:
  scenarios:
    - name: "custom_scenario"
      duration: 120
      base_stress: 0.5
```

Add to `automotive_driver_ai/simulation/engine.py`:
```python
stress_curves = {
    "custom_scenario": lambda t: 0.5 + 0.2 * np.sin(t / 10),
}
```

## Performance Metrics

Monitor these key metrics:

- **Stress Reduction**: Percentage reduction from baseline
- **Intervention Frequency**: Per minute
- **Response Time**: Latency to make decision
- **Effectiveness**: Stress change after intervention

## Advanced Scenarios

### Multiple Concurrent Stressors

```python
# Heavy traffic + Night + Fatigue
scenario = "heavy_traffic_night"
```

### Intervention Effectiveness Testing

```bash
# Compare stress with/without AI
python scripts/run_simulation.py --scenario heavy_traffic --no_intervention
python scripts/run_simulation.py --scenario heavy_traffic --with_intervention
```

## Next Steps

1. [Demo Guide](DEMO.md) - Generate visualization videos
2. [Inference Guide](INFERENCE.md) - Real-time processing
3. [Validation Guide](VALIDATION.md) - Test scenarios
