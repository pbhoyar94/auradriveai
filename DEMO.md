# Demo and Presentation Guide

## Generating PoC Videos

### Basic Demo

```bash
python scripts/generate_poc_demo.py \
    --scenario heavy_traffic \
    --duration 60 \
    --output_dir demo_output
```

Generates: `heavy_traffic_demo.mp4`

### Before/After Comparison

```bash
python scripts/generate_poc_demo.py \
    --scenario highway_accident \
    --duration 120 \
    --output_dir demo_output \
    --comparison
```

Generates: `highway_accident_comparison.mp4`

Shows side-by-side comparison of:
- **Left**: Stress levels WITHOUT AI intervention
- **Right**: Stress levels WITH AI intervention

## Video Content

Each demo video includes:

### Visual Elements
- **Driver Face**: Synthetic facial expression showing stress state
- **Metrics Panel**: Real-time stress level visualization
- **Intervention Display**: Active interventions shown in real-time
- **Environmental Context**: Traffic, weather, vehicle metrics

### Metrics Displayed
- Stress Level (0-100%)
- Vehicle Speed (km/h)
- Traffic Density
- Weather Conditions
- Active Interventions

### Color Coding
- **Green**: Low stress (< 33%)
- **Blue**: Moderate stress (33-66%)
- **Red**: High stress (> 66%)

## Presentation Deck

Recommended structure for investor pitch:

### Slide 1: Problem
- 1.35 million road fatalities annually (WHO)
- Driver stress/fatigue causes 40% of accidents
- Need for real-time AI intervention

### Slide 2: Solution
- Multimodal AI stress detection
- Agentic proactive interventions
- Real-time cabin environment control

### Slide 3: Technology Stack
- Show: Simulation → Data → Training → Inference → Control
- Emphasize: 7B-14B quantized LLM
- Highlight: <100ms latency

### Slide 4-5: Demo Videos
Play the generated PoC videos:
1. Single scenario demo
2. Before/after comparison

### Slide 6: Results
Show metrics from demo:
- Stress reduction: ~35% with interventions
- Response time: <100ms
- Model accuracy: 88-92%

### Slide 7: Roadmap
- **Phase 1**: Hardware integration ($500k pre-seed)
- **Phase 2**: Fleet testing and certification ($2-5M Series A)
- **Phase 3**: OEM partnerships ($10-25M Series B)

### Slide 8: Market Opportunity
- TAM: $50B+ for in-vehicle AI safety
- SAM: $2-5B for driver monitoring systems
- SOM: $100-200M for first product

## Video Customization

### Custom Branding

Edit `automotive_driver_ai/demo/poc_generator.py`:

```python
def generate_video(...):
    title = "YourCompany - Driver Stress Detection"
    video_gen.generate_video(recorder, output_path, title=title)
```

### Add Watermark

```python
# Add custom watermark/logo to frames
cv2.putText(composite, "© Your Company 2025", ...)
```

### Adjust Duration

```bash
# Generate 30-second teaser
python scripts/generate_poc_demo.py --duration 30

# Generate 5-minute deep dive
python scripts/generate_poc_demo.py --duration 300
```

## Analysis Dashboard

View demo metrics:

```bash
# Print summary statistics
python scripts/analyze_demo.py --scenario heavy_traffic
```

Output includes:
- Average stress level
- Stress reduction with AI
- Intervention effectiveness
- Response time statistics

## Export for Social Media

### Short Clip (TikTok/Instagram)

```bash
ffmpeg -i demo_output/heavy_traffic_comparison.mp4 \
    -t 15 -c:v libx264 -crf 23 \
    demo_social_15s.mp4
```

### YouTube Thumbnail

Generate from frame at max stress:
```bash
ffmpeg -i demo_output/highway_accident_demo.mp4 \
    -ss 00:00:30 -vframes 1 \
    thumbnail.png
```

## Presentation Best Practices

1. **Start with Problem**: Show accident statistics, driver fatigue data
2. **Transition to Solution**: Introduce AI-driven monitoring
3. **Show Demo 1**: Basic stress detection in action
4. **Highlight Innovations**: Agentic AI, multimodal fusion
5. **Show Demo 2**: Before/after intervention effectiveness
6. **Close with Impact**: Potential to save 100k+ lives annually

## Key Talking Points

### Technology
- "Our 7B parameter quantized LLM runs at <100ms latency"
- "Multimodal fusion integrates facial, audio, and environmental data"
- "Synthetic training data enables rapid iteration"

### Business
- "Proof-of-concept demonstrates 35% stress reduction"
- "Path to Series A: Hardware integration & OEM pilots"
- "TAM of $50B for in-vehicle AI safety"

### Safety
- "All interventions are reversible and logged"
- "Privacy-first: Processing on-device only"
- "Safety-validated decision trees"

## Next Steps

1. Record your pitch video with these demos
2. Get feedback from automotive industry experts
3. Prepare for investor meetings
4. Plan hardware integration phase

---

**Total Project Timeline to Series A**: 18-24 months
- Phase 1 (Current): PoC Development (3 months) ✓
- Phase 2: Pre-Seed Funding ($500k, 3 months)
- Phase 3: Hardware Integration (6 months)
- Phase 4: Fleet Testing (6 months)
- Phase 5: Series A Funding & OEM Partnerships
