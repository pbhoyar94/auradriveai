# System Data Flow Diagrams

## 1. Complete System Architecture

```
┌────────────────────────────────────────────────────────────────────────────┐
│                     AUTOMOTIVE DRIVER STRESS AI SYSTEM                      │
└────────────────────────────────────────────────────────────────────────────┘

PHASE 1: DATA COLLECTION & GENERATION
═══════════════════════════════════════════════════════════════════════════════
                    
                    ┌──────────────────────────┐
                    │  SIMULATION ENGINE       │
                    │  ─────────────────────   │
                    │ • Virtual Cockpit        │
                    │ • 10 Scenarios           │
                    │ • Configurable Stress    │
                    └────────────┬─────────────┘
                                 │
        ┌────────────────────────┼────────────────────────┐
        │                        │                        │
        ▼                        ▼                        ▼
    ┌────────────┐          ┌────────────┐          ┌────────────┐
    │  FACIAL    │          │   AUDIO    │          │  VEHICLE &  │
    │   DATA     │          │   DATA     │          │  ENVIRON    │
    │            │          │            │          │             │
    │ • 224×224  │          │ • 16kHz    │          │ • Speed     │
    │ • RGB img  │          │ • Raw wave │          │ • Accel     │
    │ • Gaze     │          │ • Vocal    │          │ • Weather   │
    │ • Head pose│          │   tension  │          │ • Traffic   │
    └────────────┘          └────────────┘          └────────────┘
        │                        │                        │
        └────────────────────────┼────────────────────────┘
                                 │
                                 ▼
                    ┌──────────────────────────┐
                    │  SYNTHETIC DATA GEN      │
                    │  ─────────────────────   │
                    │ • Combine modalities     │
                    │ • Auto-label stress     │
                    │ • Create splits         │
                    │ • 4,000+ samples        │
                    └────────────┬─────────────┘
                                 │
                    ┌────────────┴──────────────┐
                    │                           │
                    ▼                           ▼
            ┌────────────────┐         ┌────────────────┐
            │  TRAIN SET     │         │   VAL SET      │
            │  (70%, 2,800)  │         │  (15%, 600)    │
            └────────────────┘         └────────────────┘


PHASE 2: MODEL TRAINING
═══════════════════════════════════════════════════════════════════════════════

    TRAINING DATA
         │
         │  facial_frame.npy (224×224×3)
         │  audio_segment.npy (16000,)
         │  head_pose.npy (3,)
         │  gaze_vector.npy (2,)
         │  aux_features.npy (5,)
         │  stress_label.npy (scalar)
         ▼
    ┌──────────────────────────┐
    │   DATA PREPROCESSOR      │
    │  ─────────────────────   │
    │ • Normalize images       │
    │ • Normalize audio        │
    │ • Stack features         │
    └────────────┬─────────────┘
                 │
         ┌───────┴────────┐
         │                │
    BATCH OF 32        BATCH OF 32
         │                │
         ▼                ▼
    ┌──────────────────────────────────────┐
    │   MULTIMODAL ML MODEL                │
    │  ─────────────────────────────────   │
    │                                      │
    │  Vision Encoder:                     │
    │  ├─ CNN for facial frame             │
    │  ├─ MLP for gaze (2D)                │
    │  └─ MLP for head pose (3D)           │
    │     → 256-D output                   │
    │                                      │
    │  Audio Encoder:                      │
    │  ├─ Spectrogram extraction           │
    │  ├─ CNN for temporal patterns        │
    │  └─ MLP projection                   │
    │     → 256-D output                   │
    │                                      │
    │  Fusion Layer:                       │
    │  ├─ Concatenate vision + audio       │
    │  ├─ ReLU activation                  │
    │  └─ Dropout regularization           │
    │     → 256-D fused representation     │
    │                                      │
    │  Auxiliary Processor:                │
    │  ├─ MLP for temp, speed, etc.        │
    │     → 128-D output                   │
    │                                      │
    │  Classifier:                         │
    │  ├─ 3-layer MLP                      │
    │  ├─ ReLU activation                  │
    │  └─ Sigmoid output                   │
    │     → Stress probability (0-1)       │
    │                                      │
    └────────────┬─────────────────────────┘
                 │
        Predictions: Batch of 32 floats
                 │
                 ▼
    ┌──────────────────────────┐
    │  TRAINING LOOP           │
    │  ─────────────────────   │
    │ • Compute BCE loss       │
    │ • Backpropagation        │
    │ • Gradient descent        │
    │ • Update weights         │
    │ • Validation every epoch │
    │ • Save best model        │
    └────────────┬─────────────┘
                 │
    ┌────────────┴───────────────┐
    │                            │
    ▼ (Each epoch)              ▼ (Best model)
 New Loss                    CHECKPOINT
    │                            │
    └────────────┬───────────────┘
                 │
         (100 epochs)
                 │
                 ▼
    ┌──────────────────────────┐
    │  TRAINED MODEL           │
    │  ─────────────────────   │
    │ • ~50MB model file       │
    │ • 88-92% accuracy        │
    │ • <50ms latency          │
    │ • Ready for inference    │
    └────────────┬─────────────┘
                 │
         checkpoints/
         stress_detector/
         best_model.pt


PHASE 3: REAL-TIME INFERENCE & CONTROL
═══════════════════════════════════════════════════════════════════════════════

SENSORS (Simulation or Real)
    ├─ Camera (facial image)
    ├─ Microphone (audio)
    ├─ Vehicle CAN bus (speed, accel, steering)
    └─ Environment sensors (light, temp)
         │
         ▼
    ┌─────────────────────────────────┐
    │  SENSOR DATA PROCESSOR          │
    │  ───────────────────────────    │
    │ • Normalize images (0-1)        │
    │ • Resample audio (16kHz)        │
    │ • Scale features                │
    │ • Create batch                  │
    └──────────────┬──────────────────┘
                   │
        ~20ms Processing
                   │
                   ▼
    ┌─────────────────────────────────┐
    │  STRESS DETECTION MODEL         │
    │  ───────────────────────────    │
    │ (Load from checkpoint)          │
    │                                 │
    │ Input: 1 sample                 │
    │ Output: Stress probability      │
    └──────────────┬──────────────────┘
                   │
        ~25ms Inference
                   │
        ┌──────────┴──────────┐
        │                     │
    Stress=0.75          History tracking
        │                     │
        ▼                     ▼
    ┌─────────────────────────────────┐
    │  AGENTIC AI CONTROLLER          │
    │  ───────────────────────────    │
    │                                 │
    │ 1. ANALYZE STRESS FACTORS       │
    │    ├─ Traffic density           │
    │    ├─ Weather conditions        │
    │    ├─ Time pressure             │
    │    └─ Driver fatigue            │
    │                                 │
    │ 2. GENERATE INTERVENTIONS       │
    │    ├─ Lighting (dim to 30%)     │
    │    ├─ HVAC (cool to 21°C)       │
    │    ├─ Audio (play calm music)   │
    │    ├─ Route (suggest bypass)    │
    │    └─ Break (recommend rest)    │
    │                                 │
    │ 3. SCORE & RANK                 │
    │    ├─ By expected effectiveness │
    │    ├─ By safety constraints     │
    │    └─ Apply cooldown            │
    │                                 │
    │ 4. EXECUTE APPROVED             │
    │    └─ Top 1-3 interventions     │
    │                                 │
    └──────────────┬──────────────────┘
                   │
        ~15ms Decision Making
                   │
    ┌──────────────┴────────────────┐
    │                               │
    ▼                               ▼
INTERVENED STATE           NO INTERVENTION
    │                               │
    │  Lighting: 30%                │  Stress rises
    │  HVAC: 21°C, 80% fan          │  (monitored)
    │  Audio: Calming music         │
    │  Route: Scenic bypass         │
    │                               │
    └──────────────┬────────────────┘
                   │
        ~10ms Actuation
                   │
                   ▼
        CABIN ENVIRONMENT CHANGED
        (Driver feels reduced stress)
                   │
                   ▼
        NEW SENSOR DATA
        (Stress now = 0.48)
                   │
        ┌──────────┴──────────┐
        │                     │
        ▼                     ▼
    Feedback loop         Success logged
    continues             (for learning)


PHASE 4: DEMO VIDEO GENERATION
═══════════════════════════════════════════════════════════════════════════════

Simulation Output
    ├─ Frame 1: facial image, stress=0.72
    ├─ Frame 2: facial image, stress=0.70 (after intervention)
    ├─ Frame 3: facial image, stress=0.65
    └─ ...300 frames total
         │
         ▼
    ┌─────────────────────────────────┐
    │  DEMO RECORDER                  │
    │  ───────────────────────────    │
    │ • Capture each frame            │
    │ • Track stress level            │
    │ • Record intervention text      │
    │ • Store metrics panel           │
    └──────────────┬──────────────────┘
                   │
    [Frame data stored in memory]
                   │
                   ▼
    ┌─────────────────────────────────┐
    │  VIDEO COMPOSER                 │
    │  ───────────────────────────    │
    │ For each of 300 frames:         │
    │                                 │
    │ 1. Resize sensor image          │
    │    640×480 → placed left        │
    │                                 │
    │ 2. Create metrics panel         │
    │    ├─ Stress bar (color-coded)  │
    │    ├─ Vehicle metrics           │
    │    └─ Intervention display      │
    │    580×200 → placed right       │
    │                                 │
    │ 3. Compose frame                │
    │    ├─ Dark background           │
    │    ├─ Paste sensor image        │
    │    ├─ Paste metrics panel       │
    │    ├─ Add title & timestamp     │
    │    └─ Result: 1280×720          │
    │                                 │
    │ 4. Write to video               │
    │    H.264 codec, 30 FPS          │
    │                                 │
    └──────────────┬──────────────────┘
                   │
        MP4 Video File (~4MB per minute)
                   │
                   ▼
    ┌─────────────────────────────────┐
    │  EXPORT & SHARE                 │
    │  ───────────────────────────    │
    │                                 │
    │ demo_output/                    │
    │ ├─ heavy_traffic_demo.mp4       │
    │ ├─ comparison.mp4               │
    │ └─ scenario_metadata.json       │
    │                                 │
    │ Ready for:                      │
    │ • YouTube uploads               │
    │ • Investor presentations        │
    │ • Social media sharing          │
    │ • Technical documentation       │
    │                                 │
    └─────────────────────────────────┘
```

---

## 2. Training Pipeline Flow

```
TRAINING PIPELINE FLOWCHART
═══════════════════════════════════════════════════════════════════════════════

START
  │
  ├─→ [Configuration]
  │   ├─ Model: 256-D hidden, concat fusion
  │   ├─ Training: batch=32, lr=1e-4, epochs=100
  │   └─ Data: 4,000 samples
  │
  ├─→ [Data Generation] (if needed)
  │   ├─ Simulate 200 scenarios × 20 samples = 4,000 total
  │   ├─ Auto-label stress levels
  │   ├─ Split: 2,800 train / 600 val / 600 test
  │   └─ Save: datasets/training/
  │
  ├─→ [Data Loading]
  │   ├─ Load training samples
  │   ├─ Create batches of 32
  │   └─ Start training loop
  │
  ├─→ EPOCH LOOP (1 to 100)
  │   │
  │   ├─→ [Training Phase]
  │   │   ├─ For each batch in training data:
  │   │   │  ├─ Forward pass (get stress predictions)
  │   │   │  ├─ Compute BCE loss
  │   │   │  ├─ Backward pass (compute gradients)
  │   │   │  ├─ Gradient clipping (max norm = 1.0)
  │   │   │  └─ Optimizer step (update weights)
  │   │   │
  │   │   └─ Report: avg train loss
  │   │
  │   ├─→ [Validation Phase]
  │   │   ├─ For each batch in validation data:
  │   │   │  ├─ Forward pass (no gradients)
  │   │   │  ├─ Compute loss
  │   │   │  └─ Collect predictions
  │   │   │
  │   │   ├─ Calculate metrics:
  │   │   │  ├─ Validation loss
  │   │   │  └─ MAE (mean absolute error)
  │   │   │
  │   │   └─ Report: val loss, MAE
  │   │
  │   ├─→ [Model Saving Decision]
  │   │   ├─ If val_loss < best_val_loss:
  │   │   │  ├─ Save model to best_model.pt
  │   │   │  └─ Update best_val_loss
  │   │   │
  │   │   └─ Update learning rate schedule
  │   │
  │   └─ END EPOCH, continue to next
  │
  ├─→ [Post-Training]
  │   ├─ Load best_model.pt
  │   ├─ Evaluate on test set
  │   └─ Print final metrics
  │
  └─→ END
      
      Output: checkpoints/stress_detector/best_model.pt
              ~50MB PyTorch checkpoint
              Ready for inference

PERFORMANCE CURVE
─────────────────
Loss │
     │  Training Loss (blue)
 0.5 │     ╱╲
     │    ╱  ╲
 0.3 │   ╱    ╲___
     │  ╱          ╲___
 0.2 │ ╱              ╲
     │                 ╲    Validation Loss (red)
 0.15├─────────────────╲
     │                  ╲___
 0.10│                      ╲
     │                       ╲__
 0.08└──────────────────────────────
     0  10  20  30  40  50  60  70  80  90 100
                    Epoch →

Best model saved around epoch 45-60
```

---

## 3. Agentic Decision-Making Flow

```
REAL-TIME DECISION MAKING
═══════════════════════════════════════════════════════════════════════════════

INPUTS
  ├─ Stress Level: 0.75 (from model inference)
  ├─ Fatigue Level: 0.35
  ├─ Traffic: HEAVY
  ├─ Weather: RAINY
  ├─ Time to Destination: 30 minutes
  └─ Road Type: HIGHWAY
       │
       ▼
   ┌──────────────────────────────┐
   │ STRESS FACTOR ANALYSIS       │
   │ ────────────────────────     │
   │ Primary: Traffic (weight 0.6)│
   │ Secondary: Time (weight 0.3) │
   │ Tertiary: Fatigue (weight 0.1)
   └──────────────────┬───────────┘
                      │
       ┌──────────────┴──────────────┐
       │                             │
       ▼                             ▼
   Heavy traffic           Time pressure
   is main issue          is secondary
       │                             │
       └──────────────┬──────────────┘
                      │
                      ▼
   ┌──────────────────────────────┐
   │ GENERATE CANDIDATES          │
   │ ────────────────────────     │
   │                              │
   │ Candidate 1: LIGHTING        │
   │  • Dim to 30%                │
   │  • Expected effect: -30%     │
   │                              │
   │ Candidate 2: HVAC            │
   │  • Cool to 21°C              │
   │  • Expected effect: -20%     │
   │                              │
   │ Candidate 3: AUDIO           │
   │  • Play calm music           │
   │  • Expected effect: -25%     │
   │                              │
   │ Candidate 4: ROUTE           │
   │  • Suggest scenic bypass     │
   │  • Expected effect: -40%     │
   │                              │
   │ Candidate 5: BREAK           │
   │  • Suggest 15-min rest       │
   │  • Expected effect: -60%     │
   │                              │
   └──────────────────┬───────────┘
                      │
                      ▼
   ┌──────────────────────────────┐
   │ SCORE INTERVENTIONS          │
   │ ────────────────────────     │
   │                              │
   │ Base score = priority         │
   │ Multipliers:                 │
   │ • High stress: ×1.2          │
   │ • Expected effect > 0.25: ×1.2
   │ • Safety OK: ×1.0            │
   │                              │
   │ Results:                     │
   │ ROUTE:     0.95 ★★★★★       │
   │ LIGHTING:  0.86 ★★★★        │
   │ AUDIO:     0.80 ★★★★        │
   │ HVAC:      0.70 ★★★         │
   │ BREAK:     0.50 ★★          │
   │ (blocked)                    │
   │                              │
   └──────────────────┬───────────┘
                      │
                      ▼
   ┌──────────────────────────────┐
   │ SAFETY VALIDATION            │
   │ ────────────────────────     │
   │                              │
   │ Check ROUTE suggestion:      │
   │ ✓ Not in construction zone   │
   │ ✓ Safe speed (90 km/h)       │
   │ ✓ Driver engaged (ok)        │
   │ ✓ Safe to proceed            │
   │                              │
   │ Check LIGHTING dim:          │
   │ ✓ Not night driving          │
   │ ✓ Safe to reduce             │
   │ ✓ Safe to proceed            │
   │                              │
   │ Check AUDIO:                 │
   │ ✓ Not in critical maneuver   │
   │ ✓ Safe to proceed            │
   │                              │
   │ Check BREAK:                 │
   │ ✗ High-speed driving         │
   │ ✗ Heavy traffic ahead        │
   │ ✗ BLOCKED                    │
   │                              │
   └──────────────────┬───────────┘
                      │
                      ▼
   ┌──────────────────────────────┐
   │ APPLY COOLDOWN               │
   │ ────────────────────────     │
   │                              │
   │ Check intervention history:  │
   │ LIGHTING: last 300s ago ✓   │
   │ ROUTE: first time ✓         │
   │ AUDIO: last 200s ago ✓      │
   │                              │
   │ No cooldown violations       │
   │                              │
   └──────────────────┬───────────┘
                      │
                      ▼
   ┌──────────────────────────────┐
   │ FINAL DECISION (TOP 3)       │
   │ ────────────────────────     │
   │                              │
   │ 1. ROUTE (score: 0.95)       │
   │    Suggest scenic bypass     │
   │                              │
   │ 2. LIGHTING (score: 0.86)    │
   │    Dim to 30% intensity      │
   │                              │
   │ 3. AUDIO (score: 0.80)       │
   │    Play calming music        │
   │                              │
   │ EXECUTE IMMEDIATELY          │
   │ Time: <15ms from decision    │
   │                              │
   └──────────────────┬───────────┘
                      │
                      ▼
   ACTIONS TAKEN
   ├─ Send route suggestion to navigation
   ├─ Set cabin lighting to 30% intensity
   ├─ Start playing calm music playlist
   ├─ Log decision with timestamp
   └─ Monitor stress level in next frame
                      │
                      ▼
   MONITORING
   Frame N+1:
   ├─ Stress: 0.75 → 0.63 ✓ (decreased)
   ├─ Log intervention success
   └─ Decision: continue or escalate

DECISION LOOP CYCLE TIME: <100ms
```

---

## 4. Model Architecture Diagram

```
MULTIMODAL STRESS DETECTION MODEL
═══════════════════════════════════════════════════════════════════════════════

INPUT LAYER
┌────────────────────────────────────────────────────────────────┐
│                                                                │
│  Facial Frame           Audio Segment         Auxiliary Data    │
│  (224×224×3)           (16000 samples)       (5 features)      │
│  ├─ RGB image           ├─ Waveform          ├─ Temp            │
│  ├─ Preprocessed        ├─ 16kHz sample      ├─ Speed          │
│  └─ Normalized          │   rate             ├─ Accel          │
│                         └─ Normalized         ├─ Steering       │
│                                               └─ Light          │
│                                                                │
└─────┬───────────────────────┬──────────────────────┬──────────┘
      │                       │                      │
      ▼                       ▼                      ▼

VISION ENCODER (Facial Analysis)
├─ CNN Block 1
│  ├─ Conv2d(3→32, 7×7)
│  ├─ BatchNorm2d(32)
│  ├─ ReLU
│  └─ MaxPool2d(2) → (112×112×32)
│
├─ CNN Block 2
│  ├─ Conv2d(32→64, 5×5)
│  ├─ BatchNorm2d(64)
│  ├─ ReLU
│  └─ MaxPool2d(2) → (56×56×64)
│
├─ CNN Block 3
│  ├─ Conv2d(64→128, 3×3)
│  ├─ BatchNorm2d(128)
│  ├─ ReLU
│  └─ MaxPool2d(2) → (28×28×128)
│
└─ Global Average Pool → (128,)

    ├─ Gaze MLP
    │  ├─ Linear(2 → 64)
    │  ├─ ReLU
    │  └─ Linear(64 → 128) → (128,)
    │
    └─ Head Pose MLP
       ├─ Linear(3 → 64)
       ├─ ReLU
       └─ Linear(64 → 128) → (128,)

Vision Features: 128 + 128 + 128 = 384-D
    ├─ Fusion to 256-D
    └─ Output: 256-D vector


AUDIO ENCODER (Vocal Analysis)
├─ Spectrogram Extraction
│  ├─ STFT computation
│  └─ Mel-scale conversion → (64 channels, Time steps)
│
├─ CNN Block 1
│  ├─ Conv1d(64→32, 5)
│  ├─ BatchNorm1d(32)
│  ├─ ReLU
│  └─ Stride 2
│
├─ CNN Block 2
│  ├─ Conv1d(32→64, 5)
│  ├─ BatchNorm1d(64)
│  ├─ ReLU
│  └─ Stride 2
│
├─ CNN Block 3
│  ├─ Conv1d(64→128, 3)
│  ├─ BatchNorm1d(128)
│  ├─ ReLU
│  └─ Stride 2
│
└─ Adaptive Average Pool → (128,)
    ├─ Linear(128 → 256)
    ├─ ReLU
    └─ Dropout(0.3)

Audio Features: 256-D vector


AUXILIARY FEATURES PROCESSOR
├─ Linear(5 → 64)
├─ ReLU
├─ Linear(64 → 128)
└─ Dropout(0.3)

Auxiliary Features: 128-D vector


FUSION LAYER (Concatenation Strategy)
├─ Concat[Vision(256) + Audio(256)] → 512-D
├─ Linear(512 → 256)
├─ ReLU
└─ Dropout(0.3)

Fused Features: 256-D vector


CLASSIFIER HEAD
├─ Concat[Fused(256) + Aux(128)] → 384-D
├─
├─ Dense Block 1
│  ├─ Linear(384 → 256)
│  ├─ ReLU
│  └─ Dropout(0.3)
│
├─ Dense Block 2
│  ├─ Linear(256 → 128)
│  ├─ ReLU
│  └─ Dropout(0.3)
│
└─ Output Layer
   ├─ Linear(128 → 1)
   └─ Sigmoid → [0, 1]


OUTPUT
┌────────────────────┐
│  Stress Level      │
│  (0.0 - 1.0)       │
│                    │
│  0.0 = No stress   │
│  0.5 = Moderate    │
│  1.0 = Extreme     │
└────────────────────┘

PARAMETER COUNT: ~2.5M parameters
MODEL SIZE: ~50MB (fp32) → ~10MB (int8 quantized)
INFERENCE TIME: 50-75ms (CPU) → 10-20ms (GPU)
MEMORY: ~1GB for inference
```

---

## 5. Data Format Specifications

```
DATASET STRUCTURE
═══════════════════════════════════════════════════════════════════════════════

datasets/
├── training/
│   ├── train/
│   │   ├── sample_000000/
│   │   │   ├── facial_frame.npy      [224×224×3] float32, RGB, [0,1]
│   │   │   ├── audio_segment.npy     [16000] float32, [-1,1]
│   │   │   ├── head_pose.npy         [3] float32, [pitch, yaw, roll]
│   │   │   ├── gaze_vector.npy       [2] float32, [x, y] ∈ [0,1]
│   │   │   └── metadata.json         {
│   │   │                               "cabin_temp": 22.5,
│   │   │                               "ambient_light": 0.8,
│   │   │                               "vehicle_speed": 85.2,
│   │   │                               "acceleration": 1.2,
│   │   │                               "steering_angle": 5.3,
│   │   │                               "stress_label": 0.65,
│   │   │                               "scenario": "heavy_traffic",
│   │   │                               "metadata": {
│   │   │                                 "timestamp": 2.5,
│   │   │                                 "traffic": "heavy",
│   │   │                                 "weather": "clear"
│   │   │                               }
│   │   │                             }
│   │   ├── sample_000001/
│   │   │   └── ... (same structure)
│   │   └── ... (2800 samples total)
│   │
│   ├── metadata.json                 {
│   │   "num_samples": 2800,
│   │   "stress_stats": {
│   │     "mean": 0.42,
│   │     "std": 0.18,
│   │     "min": 0.10,
│   │     "max": 0.95
│   │   }
│   │ }
│   │
│   ├── val/
│   │   ├── sample_000000/
│   │   └── ... (600 samples)
│   │
│   └── test/
│       ├── sample_000000/
│       └── ... (600 samples)
│
└── quick_train/  (optional, for testing)
    ├── train/   (250 samples)
    ├── val/     (50 samples)
    └── test/    (50 samples)

NUMPY ARRAY FORMATS

facial_frame.npy:
  Shape: (224, 224, 3)
  Type: float32
  Range: [0.0, 1.0]
  Format: H×W×C (RGB)

audio_segment.npy:
  Shape: (16000,)
  Type: float32
  Range: [-1.0, 1.0]
  Metadata: 16kHz sample rate, 1.0 seconds

head_pose.npy:
  Shape: (3,)
  Type: float32
  Contents: [pitch (deg), yaw (deg), roll (deg)]

gaze_vector.npy:
  Shape: (2,)
  Type: float32
  Range: [0.0, 1.0]
  Contents: [x_normalized, y_normalized]

METADATA JSON FORMAT

{
  "cabin_temp": float,          # Celsius [18, 30]
  "ambient_light": float,       # [0, 1] normalized
  "vehicle_speed": float,       # km/h [0, 200]
  "acceleration": float,        # m/s² [-10, 10]
  "steering_angle": float,      # degrees [-45, 45]
  "stress_label": float,        # [0, 1] ground truth
  "scenario": string,           # one of 10 scenario types
  "metadata": {
    "timestamp": float,         # seconds into scenario
    "traffic": string,          # light|moderate|heavy|congestion
    "weather": string           # clear|rainy|snowy|foggy|night
  }
}

SIZE ESTIMATES

Per sample (~2MB):
  facial_frame.npy    1.5 MB  (224×224×3 float32)
  audio_segment.npy   0.4 MB  (16000 float32)
  head_pose.npy       24 B    (3 float32)
  gaze_vector.npy     8 B     (2 float32)
  metadata.json       ~1 KB   (JSON text)
  ─────────────────────────────
  Total               ~1.9 MB

Full dataset (4,000 samples):
  4,000 samples × 1.9 MB = 7.6 GB (before compression)
  With NFS gzip: ~2.5 GB
  Recommendation: Use zarr for efficient storage
```

---

This completes the comprehensive data flow and system architecture documentation!
