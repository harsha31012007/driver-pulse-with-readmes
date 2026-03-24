# 📁 signal_processing/ — Sensor Data Analysis Module

## **📌 Folder Purpose**

This folder analyzes raw sensor data and detects events:
- **Accelerometer processing** → Detects harsh braking, acceleration, cornering, bumps
- **Audio processing** → Detects noise spikes, sustained noise, extreme noise
- **Event fusion** → Combines both sensors for intelligent stress detection
- **Confidence scoring** → Assigns confidence to each detected event

**Raw numbers in, meaningful events out.**

---

## **📂 Files in This Folder**

### **1. `accelerometer_analysis.py`**
- **Purpose:** Analyzes 3-axis motion sensor data
- **Inputs:** acceleration values (ax, ay, az in g-force), timestamps
- **Outputs:** Detected events with types: harsh_braking, harsh_acceleration, cornering, bumps
- **Key class:** `AccelerometerAnalyzer`
- **Main methods:**
  - `compute_advanced_features()` → Extract 15+ features (jerk, variance, FFT)
  - `advanced_smoothing()` → Apply 3-stage filtering
  - `detect_peaks_advanced()` → Find sudden acceleration changes
  - `classify_events_ml_inspired()` → Classify peaks as event types
  - `analyze_accelerometer_data()` → Main method that runs all steps

### **2. `audio_analysis.py`**
- **Purpose:** Analyzes audio intensity (decibel levels)
- **Inputs:** decibel levels with timestamps
- **Outputs:** Detected audio events: noise_spike, sustained_high_noise, extreme_noise
- **Key class:** `AudioAnalyzer`
- **Main methods:**
  - `smooth_signal()` → Reduce noise with rolling mean + EMA
  - `detect_noise_spikes()` → Find sudden loud sounds
  - `detect_sustained_high_noise()` → Find continuous high noise (>3 seconds)
  - `detect_extreme_noise()` → Find very loud events (>90 dB)
  - `classify_audio_events()` → Classify all audio events
  - `analyze_audio_data()` → Main orchestration method

### **3. `event_fusion.py`**
- **Purpose:** Combine accelerometer + audio events intelligently
- **Inputs:** Two lists of events (accel_events, audio_events)
- **Outputs:** Fused stress events with combined confidence
- **Key class:** `EventFusion`
- **Main methods:**
  - `find_coincident_events()` → Find accel + audio events within 5 seconds
  - `add_single_signal_events()` → Include high-confidence single-sensor events
  - `merge_overlapping_events()` → Combine overlapping events
  - `fuse_signals()` → Main orchestration method

### **4. `__init__.py`**
- Makes this a Python package
- Usually empty

---

## **⚙️ Overall Functionality**

### **What does this folder do?**

**Input:** Clean sensor data from data_ingestion folder
```
Accelerometer: 50,000 readings of (timestamp, ax, ay, az)
Audio: 10,000 readings of (timestamp, decibel_level)
```

**Output:** Detected events with meanings
```
[
  {timestamp: 10:05:00, event_type: 'harsh_braking', severity: 'high', confidence: 0.92},
  {timestamp: 10:05:00, event_type: 'noise_spike', severity: 'medium', confidence: 0.87},
  {timestamp: 10:05:00, event_type: 'driver_stress_event', severity: 'high', confidence: 0.90},
  ...
]
```

### **Processing Pipeline**

```
Accelerometer Data (50,000 pts)
        ↓
compute_advanced_features()
  ├─ magnitude = sqrt(ax² + ay² + az²)
  ├─ horizontal_magnitude = sqrt(ax² + ay²)
  ├─ jerk = rate of change of acceleration
  ├─ statistical features (variance, std dev)
  └─ frequency domain (FFT)
        ↓
advanced_smoothing() — 3 stages
  ├─ Stage 1: Median filter (remove spikes)
  ├─ Stage 2: Savitzky-Golay (smooth while keeping edges)
  └─ Stage 3: EMA (final smoothing)
        ↓
detect_peaks_advanced()
  ├─ Find braking peaks (negative dips)
  ├─ Find acceleration peaks (positive spikes)
  ├─ Find cornering peaks (lateral acceleration)
  └─ Find bump peaks (vertical acceleration)
        ↓
classify_events_ml_inspired()
  ├─ Extract features around each peak
  ├─ Calculate confidence score
  └─ Output: ACCEL_EVENTS list

                                Audio Data (10,000 pts)
                                        ↓
                                smooth_signal()
                                        ↓
                                detect_noise_spikes()
                                detect_sustained_high_noise()
                                detect_extreme_noise()
                                        ↓
                                classify_audio_events()
                                        ↓
                                Output: AUDIO_EVENTS list

ACCEL_EVENTS + AUDIO_EVENTS
        ↓
event_fusion.fuse_signals()
  ├─ find_coincident_events()
  │   └─ If harsh_brake (10:05:00) + horn (10:05:00)
  │       → Merge into stress_event with confidence 0.86
  │
  ├─ add_single_signal_events()
  │   └─ High-confidence single events also included
  │
  ├─ merge_overlapping_events()
  │   └─ Event (10-10:05) + Event (10:03-10:08) → Merged event
  │
  └─ Return: FUSED_EVENTS list
```

---

## **🔗 Dependencies**

### **This folder depends on:**
- **`data_ingestion/`** → Provides clean sensor data
- **`utils/config.py`** → Gets thresholds (HARSH_BRAKE_THRESHOLD, etc.)
- **External libraries:**
  - `scipy.signal` → Filtering and peak detection
  - `sklearn.preprocessing` → Data normalization
  - `numpy` → Numerical computing
  - `pandas` → DataFrames

### **This folder is used by:**
- **`main.py`** → Calls all three analysis methods
- **`processing/event_logger.py`** → Logs detected events
- **`processing/trip_summary.py`** → Creates trip summaries using events
- **`dashboard/app.py`** → Displays events on UI

---

## **🔄 Flow Inside Folder**

### **Example: Detecting a Harsh Braking Event**

```
Raw accelerometer data point:
  timestamp: 10:05:00, ax=0.2, ay=-0.1, az=9.81

STEP 1: compute_advanced_features()
  magnitude = sqrt(0.2² + (-0.1)² + 9.81²) = 9.81 g
  horizontal_magnitude = sqrt(0.2² + (-0.1)²) = 0.22 g
  jerk_x = rate of change of ax = 0.05 (changing slowly)
  ...14 more features...

STEP 2: advanced_smoothing()
  raw value: 0.22 g
  median filtered: 0.20 g (removed noise)
  savgol filtered: 0.19 g (smoothed)
  ema filtered: 0.18 g (weighted for recent)
  → Output: smooth_horizontal_magnitude_final = 0.18 g

STEP 3: detect_peaks_advanced()
  Is 0.18 below threshold (-0.5)?
  → NO, this is normal driving
  
  But 100 samples later...
  New value: ax = -2.5 (hard braking!)
  → magnitude drops to -2.5 g
  → YES, this is a peak!
  → Peak index = 2500

STEP 4: classify_events_ml_inspired()
  Analyze data around index 2500:
  features = {
    'min_magnitude': -2.3 g
    'max_jerk': 0.8
    'duration': 0.6 seconds
    'variance': 0.8
  }
  
  Classify with rules:
    if min_magnitude < -2.0:  # HARSH_BRAKE_THRESHOLD
        confidence = |(-2.3 - (-2.0)) / 3.0| = 0.10
        But also: duration good (0.5-2.0 s) → +0.30
        jerk high (0.8 > 0.5) → +0.52
        Total confidence: 0.92
        Severity: HIGH (confidence > 0.7)
        Event type: HARSH_BRAKING
        
  → Output event:
  {
    'timestamp': 10:05:00,
    'end_timestamp': 10:05:01,
    'event_type': 'harsh_braking',
    'severity': 'high',
    'confidence': 0.92,
    'duration_seconds': 1.0,
    'features': {...}
  }

SIMILARLY: Audio analysis detects horn at 10:05:00

STEP 5: event_fusion.fuse_signals()
  Harsh braking event @ 10:05:00 + Horn @ 10:05:00
  → Time difference = 0 seconds ✓ (within 5-second window)
  
  Apply rule:
    'harsh_braking + noise_spike' → 'high_stress'
  
  Calculate confidence:
    accel_conf = 0.92 * 0.6 = 0.552
    audio_conf = 0.87 * 0.4 = 0.348
    combined = 0.90
    
  Map to severity:
    stress_level = 'high_stress'
    confidence = 0.90 (> 0.8)
    → severity = 'high'
  
  → Output fused event:
  {
    'timestamp': 10:05:00,
    'event_type': 'driver_stress_event',
    'stress_level': 'high_stress',
    'combined_confidence': 0.90,
    'severity': 'high',
    'signal_combination': 'harsh_braking + noise_spike'
  }
```

---

## **📊 Classification Rules Reference**

### **Accelerometer Events**
| Event Type | Condition | Severity |
|------------|-----------|----------|
| harsh_braking | ax < -2.0 g | HIGH if confidence > 0.7 |
| harsh_acceleration | ax > 2.0 g | HIGH if confidence > 0.7 |
| cornering | |ay| > 0.8 g for 1-3 sec | MEDIUM |
| bumps | |az| > 1.5 g | MEDIUM |

### **Audio Events**
| Event Type | Condition | Severity |
|------------|-----------|----------|
| noise_spike | dB > 80 and rising fast | MEDIUM |
| sustained_high_noise | dB > 70 for >3 seconds | MEDIUM |
| extreme_noise | dB > 90 | HIGH |

### **Fusion Rules (Stress Detection)**
| Combination | Result | Confidence |
|-------------|--------|-----------|
| harsh_braking + noise_spike | HIGH_STRESS | 0.6*accel + 0.4*audio |
| harsh_acceleration + noise_spike | HIGH_STRESS | Weighted |
| extreme_noise + harsh_braking | CRITICAL_STRESS | Weighted |
| single high-confidence accel (>0.8 confidence) | LOW_STRESS single | 0.7*accel |

---

## **⚙️ Key Algorithms**

### **1. Three-Stage Filtering**
```
Raw data → [Median] → [Savitzky-Golay] → [EMA] → Clean signal
```
- **Why?** Remove noise while keeping real events sharp

### **2. Jerk Calculation**
```
Jerk = rate of change of acceleration
Smooth brake: low jerk
Emergency brake: high jerk
```
- **Why?** Sudden changes indicate stress or danger

### **3. FFT (Frequency Domain)**
```
Time domain: [1.2, 1.5, 1.3, 1.4, 1.2]
FFT → Frequency: vibration at 5 Hz (bumps vibrate at specific frequencies)
```
- **Why?** Some events visible only in frequency domain

### **4. Confidence Scoring**
```
0.0 = Definitely NOT an event
0.5 = Maybe an event
1.0 = Definitely an event
```
- **Why?** Users trust 90% confidence more than 30%

---

## **📝 Important Design Decisions**

### **1. Minimum Confidence Threshold (0.3)**
- Events with <30% confidence are discarded
- **Why?** Avoid too many false positives

### **2. 5-Second Coincidence Window**
- Events within 5 seconds are considered related
- **Why?** Driver reaction time ~1-2 seconds; 5 seconds is safe margin

### **3. 60-40 Weighting (Accel vs Audio)**
- Accelerometer 60%, Audio 40%
- **Why?** Accelerometer more reliable (audio has false positives from radio, passengers)

### **4. Multiple Event Types**
- Not just "stress" but specific types (harsh_braking, cornering, etc.)
- **Why?** Detailed classification enables specific recommendations

### **5. Overlapping Event Merging**
- If two events overlap, merge into one longer event
- **Why?** Avoid double-counting same incident

---

## **⚠️ Common Issues & Solutions**

### **Issue: "No events detected"**
**Solution:** Check thresholds in config.py aren't too strict. Try lowering HARSH_BRAKE_THRESHOLD from -2.0 to -1.5

### **Issue: "Too many false positives"**
**Solution:** Increase minimum confidence threshold. Change from 0.3 to 0.5

### **Issue: "Audio events detected but not accel events"**
**Solution:** Normal - audio is more sensitive. Combine with accel events via fusion

### **Issue: "Confidence scores all 0 or 1"**
**Solution:** Check feature extraction. May be missing features needed for confidence calculation

---

## **🔧 How to Extend**

### **Add new signal type (e.g., GPS speed):**
1. Create `gps_analysis.py` with `GPSAnalyzer` class
2. Add method `analyze_gps_data()` like accelerometer/audio
3. Update `event_fusion.py` to include GPS events
4. Add combination rules

### **Change detection thresholds:**
1. Edit values in `utils/config.py`
2. Don't hardcode here (makes maintenance hard)

### **Add new event type:**
1. Add detection logic to appropriate analyzer class
2. Update `classify_events_ml_inspired()` or equivalent
3. Add combination rules in `event_fusion.py`

---

## **✅ Success Criteria**

This folder works well if:
- ✅ Detects known harsh braking events (sample data has 5 deliberate harsh events)
- ✅ Confidence scores between 0.3-1.0 (not all extreme)
- ✅ Fused events have higher confidence than single events
- ✅ No events detected in smooth driving sections
- ✅ Event timestamps align with visible spikes in raw data

---

## **📚 Key Concepts**

| Concept | Meaning |
|---------|---------|
| Jerk | Rate of change of acceleration (m/s³) |
| FFT | Fast Fourier Transform (frequency analysis) |
| Savitzky-Golay | Smoothing filter that preserves peaks |
| Confidence | Probability that detection is correct (0-1) |
| Fusion | Combining multiple signals for better detection |
| Threshold | Value that separates "normal" from "event" |
