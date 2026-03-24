# 📁 processing/ — Event Logging & Trip Summarization

## **📌 Folder Purpose**

This folder converts raw analysis results into human-readable outputs:
- **Event logging** → Create detailed logs of all detected events
- **Trip summarization** → Create per-trip breakdowns with scores and recommendations
- **Output formatting** → Convert analysis to CSV files and reports

**Analysis done. Make it readable.**

---

## **📂 Files in This Folder**

### **1. `event_logger.py`**
- **Purpose:** Log all detected events in structured format
- **Inputs:** Lists of events (accel_events, audio_events, fused_events)
- **Outputs:** CSV file "flagged_moments.csv"
- **Key class:** `EventLogger`
- **Main methods:**
  - `create_flagged_moments_log()` → Create comprehensive event log
  - `log_accelerometer_events()` → Format accel events
  - `log_audio_events()` → Format audio events
  - `log_fused_events()` → Format multi-signal events
  - `ensure_output_directory()` → Create output folder if needed

### **2. `trip_summary.py`**
- **Purpose:** Create detailed per-trip summaries
- **Inputs:** Trip data, all detected events
- **Outputs:** CSV file "trip_summaries.csv", text recommendations
- **Key class:** `TripSummarizer`
- **Main methods:**
  - `create_trip_summaries()` → Main orchestration
  - `_create_single_trip_summary()` → Per-trip logic
  - `_calculate_stress_score()` → 0-10 safety metric
  - `_calculate_safety_rating()` → Excellent/Good/Average/Poor/Dangerous
  - `_generate_trip_recommendations()` → AI-powered advice
  - `save_trip_summaries()` → Save to CSV

### **3. `__init__.py`**
- Makes this a Python package

---

## **⚙️ Overall Functionality**

### **What does this folder do?**

**Input:** Raw analysis results
```
accel_events: [
  {timestamp: 10:05, event_type: harsh_braking, confidence: 0.92},
  {timestamp: 10:15, event_type: cornering, confidence: 0.65},
  ...
]

audio_events: [
  {timestamp: 10:05, event_type: noise_spike, confidence: 0.87},
  ...
]

fused_events: [
  {timestamp: 10:05, stress_level: high_stress, confidence: 0.90},
  ...
]

trips:
  trip_001: 10:00-10:45, driver_001, $75 fare
  trip_002: 11:00-12:00, driver_001, $120 fare
  ...
```

**Process:**
1. Log every event with timestamp, type, severity
2. For each trip, find all events during that trip's time
3. Calculate stress score and safety rating
4. Generate personalized recommendations

**Output:** Two CSV files

**File 1: flagged_moments.csv**
```
timestamp,end_timestamp,signal_type,event_label,severity,confidence,duration_seconds
2024-01-15 10:05:00,2024-01-15 10:05:02,ACCELEROMETER,HARSH_BRAKING,high,0.92,2.0
2024-01-15 10:05:00,2024-01-15 10:05:02,AUDIO,NOISE_SPIKE,medium,0.87,2.0
2024-01-15 10:05:00,2024-01-15 10:05:02,FUSED,HIGH_STRESS,high,0.90,2.0
...
```

**File 2: trip_summaries.csv**
```
trip_id,driver_id,duration_minutes,fare,total_events,stress_events,stress_score,safety_rating,recommendations
trip_001,driver_001,45,75,3,1,6.4,Average,"[""Multiple events—reduce speed"", ""Few issues detected""]"
trip_002,driver_001,60,120,0,0,10.0,Excellent,"[""Perfect driving!""]"
...
```

---

## **🔗 Dependencies**

### **This folder depends on:**
- **`signal_processing/`** → Provides event lists
- **`earnings_forecast/`** → (Optional) Can include earnings in trip summary
- **External libraries:**
  - `pandas` → DataFrames for CSVs
  - `json` → Serialization of complex objects

### **This folder is used by:**
- **`main.py`** → Calls to generate outputs
- **`dashboard/app.py`** → Reads CSV files for visualization

---

## **🔄 Flow Inside Folder**

### **Event Logger Workflow**

```
Raw events from signal_processing:
  ACCEL_EVENTS: 7 events
  AUDIO_EVENTS: 4 events
  FUSED_EVENTS: 5 events
  Total: 16 events

STEP 1: For each accelerometer event
  Event: {timestamp: 10:05:00, type: harsh_braking, confidence: 0.92}
  
  Find raw data point:
    accel_df[timestamp == 10:05:00]
    → ax=−2.1, ay=0.1, az=9.9
  
  Create log entry:
  {
    'timestamp': '10:05:00',
    'signal_type': 'ACCELEROMETER',
    'event_label': 'HARSH_BRAKING',
    'severity': 'high',
    'confidence': 0.92,
    'duration_seconds': 2.0,
    'raw_value': -2.1
  }

STEP 2: For each audio event
  Similar process
  
STEP 3: For each fused event
  Includes both accelerometer_event and audio_event info
  
STEP 4: Convert all to DataFrame

STEP 5: Save to CSV
  flagged_moments.csv
```

### **Trip Summarizer Workflow**

```
Input: All trips + all events

For trip_001 (10:00-10:45):
  
  STEP 1: Find events during this trip
    Events between 10:00-10:45:
      10:05: harsh_braking (accel)
      10:05: noise_spike (audio)
      10:05: driver_stress_event (fused)
      10:25: cornering (accel)
    → 4 events found
  
  STEP 2: Count event types
    Total events: 4
    Stress events (fused): 1
    Harsh braking: 1
    Harsh acceleration: 0
    Audio/noise: 1
  
  STEP 3: Calculate metrics
    Duration: 45 minutes
    Fare: $75
    Earnings per minute: $75 / 45 = $1.67/min
    Event rate: 4 events / 0.75 hours = 5.3 events/hour
  
  STEP 4: Calculate stress score
    Start: 10.0 (perfect)
    - 1 fused event × 0.5 = -0.5
    - 1 harsh accel × 0.3 = -0.3
    - 1 audio event × 0.2 = -0.2
    = 10.0 - 0.5 - 0.3 - 0.2 = 9.0
    
    Event rate modifier:
      5.3 events/hour > 0.2 threshold?
      Yes, so apply 0.8× penalty
      9.0 × 0.8 = 7.2
    
    Final stress_score: 7.2 / 10
  
  STEP 5: Map to safety rating
    7.2 → "Good" (7-8 range)
  
  STEP 6: Generate recommendations
    if events > 2: "Multiple events—reduce speed"
    if stress_score < 6: "Stressful trip"
    if harsh_braking > 2: "Maintain greater following distance"
    if earnings_per_minute < 1: "Consider different areas"
    
    → Recommendations: ["Multiple events—reduce speed"]
  
  STEP 7: Create summary row
  {
    'trip_id': 'trip_001',
    'driver_id': 'driver_001',
    'duration_minutes': 45,
    'fare': 75,
    'total_events': 4,
    'stress_events': 1,
    'harsh_braking_events': 1,
    'stress_score': 7.2,
    'safety_rating': 'Good',
    'recommendations': ['Multiple events—reduce speed']
  }

Repeat for all 150 trips
→ Save to trip_summaries.csv
```

---

## **📊 Stress Score Calculation**

```
Formula:
  base_score = 10.0
  score -= (num_fused_events × 0.5)
  score -= (num_harsh_events × 0.3)
  score -= (num_audio_events × 0.2)
  
  if event_rate > 0.2 events/min:
    score *= 0.8  # Penalize intense trips
  
  score = max(0, score)  # Don't go below 0

Examples:
  Perfect trip (0 events):
    10.0 → Score: 10.0/10 → "Excellent"
  
  One harsh braking:
    10.0 - 0.3 = 9.7 → Score: 9.7/10 → "Excellent"
  
  One fused event (accel + audio):
    10.0 - 0.5 = 9.5 → Score: 9.5/10 → "Excellent"
  
  5 events in 30 minutes (high rate):
    10.0 - 0.5×3 - 0.3×2 = 8.0
    Event rate: 10 events/hr > 0.2
    8.0 × 0.8 = 6.4 → Score: 6.4/10 → "Average"
  
  Very bad trip:
    Many events, high rate
    Final: 2.5 → Score: 2.5/10 → "Dangerous"
```

---

## **🎯 Recommendation Engine**

### **Rules for Recommendations**

```
if harsh_braking_count > 2:
  "Maintain greater following distance on highways"

if harsh_acceleration_count > 2:
  "Avoid aggressive acceleration—smooth is better"

if cornering_count > 3:
  "Reduce speed on turns—you're leaning too much"

if noise_events > 5:
  "Stressful environment—consider different areas"

if stress_score < 4:
  "🚨 URGENT: Very stressful trip—take a break?"

if stress_score < 6:
  "A few safety issues—review driving technique"

if safety_rating == "Excellent" and earnings_high:
  "Great driving today! Keep it up!"

if peak_hour_trip and earnings_low:
  "Peak hours but low earnings—try different route"

if event_rate > 10 per hour:
  "🔴 Very high event rate—slow down significantly"
```

---

## **📝 Important Design Decisions**

### **1. Event Weighting**
```
Fused events (multi-signal) -0.5 points = Most serious
Harsh events (single high-confidence) -0.3 points
Audio events -0.2 points = Least serious

Why?
  Fused = multiple sensors agree = definitely stressful
  Single = could be false positive
```

### **2. Event Rate Penalty**
```
Same number of events in:
  - 1 hour trip: 4 events = 4 events/hr (low penalty)
  - 20-min trip: 4 events = 12 events/hr (high penalty)
  
Why?
  Constant stressful events = worse than rare events
```

### **3. Per-Trip instead of Per-Driver**
```
Why per-trip instead of daily summary?
  - Different routes = different difficulty
  - Different times = different conditions
  - Driver sees specific improvement areas
```

### **4. Hardcoded Recommendation Rules**
```
Why not ML/neural network?
  - Explainable (users understand why they got advice)
  - Fast (no model training)
  - Reliable (no surprise predictions)
  - Easy to update (change rules, not retrain model)
```

---

## **⚠️ Common Issues & Solutions**

### **Issue: "All trips have score 10.0"**
**Solution:** Check events are being found. Verify none of the event lists are empty.

### **Issue: "Trip summary shows 0 events but I see events in flagged_moments.csv"**
**Solution:** Timestamp mismatch. Check trip times align with event timestamps. May need timezone handling.

### **Issue: "Recommendations all the same generic text"**
**Solution:** Check recommendation rules. May need to lower thresholds (e.g., harsh_braking_count > 1 instead of > 2).

### **Issue: "Confidence scores already decimal (0.87) in CSV but showing as 87"**
**Solution:** Check serialization. May be multiplying by 100 unnecessarily.

---

## **🔧 How to Extend**

### **Add earnings-based scoring:**
1. Include earnings_per_minute in stress calculation
2. Penalize low-earning stressful trips more
3. Reward high-earning smooth trips

### **Add time-of-day context:**
1. Adjust recommendations based on peak vs off-peak
2. Add weather/traffic severity to context
3. Peak hour high stress = acceptable; off-peak high stress = concerning

### **Add driver history:**
1. Compare this trip to driver's average
2. "Better than your typical trip" vs "Below average"
3. Show improvement trends over time

### **Add social features:**
1. Add driver rank/percentile in recommendations
2. "You're in top 20% of safety for your city"
3. Motivate with comparisons

---

## **✅ Success Criteria**

This folder works well if:
- ✅ flagged_moments.csv has all 16 detected events (if 16 were detected)
- ✅ Each trip in trip_summaries.csv has matching file event count
- ✅ Stress scores between 0-10 (not outside range)
- ✅ High-event trips have low scores (inverse relationship)
- ✅ Recommendations are specific (not generic)
- ✅ Safety ratings align with scores (score 9 = Excellent)
- ✅ Files save without errors to ./outputs/

---

## **📚 Key Concepts**

| Term | Meaning |
|------|---------|
| Flagged event | Any detected stress/safety event |
| Trip summary | Per-trip breakdown with score and advice |
| Stress score | 0-10 metric of trip difficulty |
| Safety rating | Qualitative category (Excellent/Dangerous) |
| Event rate | Events per hour during trip |
| Serialization | Converting objects to JSON/CSV format |
