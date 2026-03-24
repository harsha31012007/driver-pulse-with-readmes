# 🚗 Driver Pulse - Complete Documentation Index

## **Welcome to Driver Pulse Documentation**

This folder contains **comprehensive documentation** for the Driver Pulse project - an AI-powered analytics platform for rideshare drivers. All documentation follows a simple, clear structure designed for both technical and non-technical audiences.

---

## **📚 Documentation Overview**

| Document | Purpose | Best For | Read Time |
|----------|---------|----------|-----------|
| **[CODE_EXPLANATIONS.md](CODE_EXPLANATIONS.md)** | Line-by-line code analysis of 6 core files | Developers, code reviewers | 60 min |
| **[README_data_ingestion.md](README_data_ingestion.md)** | Data loading and validation module | Understanding input pipeline | 15 min |
| **[README_signal_processing.md](README_signal_processing.md)** | Sensor analysis and event detection algorithms | Understanding how events are detected | 20 min |
| **[README_earnings_forecast.md](README_earnings_forecast.md)** | Velocity calculation and goal prediction | Understanding earnings analysis | 15 min |
| **[README_processing.md](README_processing.md)** | Event logging and trip summarization | Understanding output generation | 15 min |
| **[README_utils.md](README_utils.md)** | Configuration, logging, and helper utilities | Understanding shared tools | 15 min |
| **[README_dashboard.md](README_dashboard.md)** | Streamlit web interface and visualizations | Understanding user interface | 20 min |
| **[README_docs.md](README_docs.md)** | Architecture, design decisions, progress | Understanding system philosophy | 15 min |

---

## **🎯 Quick Start: Choose Your Path**

### **Path 1: "I want to understand the whole system" (1 hour)**
```
1. Read this file → Overview
2. Read README_docs.md → Architecture and design
3. Read CODE_EXPLANATIONS.md → See code in action
```
**Output:** Deep understanding of how Driver Pulse works

---

### **Path 2: "I want to fix a bug in the data pipeline" (30 min)**
```
1. Read CODE_EXPLANATIONS.md (main.py section) → Understand pipeline
2. Read README_data_ingestion.md → Learn input stage
3. Read README_signal_processing.md → Potentially problematic stage
```
**Output:** Know where the bug likely is and how to fix it

---

### **Path 3: "I want to add a new feature" (45 min)**
```
1. Read README_docs.md → Learn design philosophy
2. Read ARCHITECTURE section → Understand where new feature fits
3. Read relevant README → Understand the module where you'll add code
4. Read CODE_EXPLANATIONS.md → See code patterns
```
**Output:** Ready to implement new feature properly

---

### **Path 4: "I want to understand just the dashboard" (20 min)**
```
1. Read README_dashboard.md → All pages explained
2. Read CODE_EXPLANATIONS.md (skip non-dashboard sections) → Optional detail
```
**Output:** Know what each dashboard page does

---

### **Path 5: "I'm presenting this to managers" (30 min)**
```
1. Read README_docs.md → Progress and roadmap
2. Read this file → Overall capabilities
3. Read relevant README → Deep-dive for questions
```
**Output:** Can answer most business questions

---

## **🏗️ System Architecture at a Glance**

### **The 7-Stage Pipeline**

```
Raw Data Files (CSVs)
        ↓
[1] DATA INGESTION (Load & Validate)
        ↓
Clean, normalized data
        ↓
[2] SIGNAL PROCESSING (Analyze Sensors)
        ↓
Detected events with confidence scores
        ↓
[3] EVENT FUSION (Combine Signals)
        ↓
Confirmed events with stress levels
        ↓
[4] EARNINGS ANALYSIS (Calculate Velocity & Goals)
        ↓
Financial metrics and forecasts
        ↓
[5] OUTPUT GENERATION (Create Reports)
        ↓
CSV files ready for analysis
        ↓
[6] WEB DASHBOARD (Visualize Results)
        ↓
[7] USER RECEIVES INSIGHTS
        ↓
Better driving decisions
```

### **Key Components**

**Input:**
- Driver data (ID, contact, vehicle)
- Trip data (start/end, earnings)
- Accelerometer sensor data (harsh braking, acceleration)
- Audio sensor data (engine noise, sounds)
- Goal targets (weekly earnings, safety scores)

**Processing:**
- Data cleaning and normalization
- 3-stage signal filtering (Median → Savitzky-Golay → EMA)
- Jerk calculation (rate of acceleration change)
- FFT analysis (frequency domain)
- Multi-signal confidence weighting
- Rolling window calculations

**Output:**
- `flagged_moments.csv` - All detected events with confidence scores
- `trip_summaries.csv` - Per-trip metrics and recommendations
- Web dashboard - 7 pages of interactive visualizations

---

## **📂 Folder Structure & What's Where**

```
driver-pulse-main/
├── README.md                          ← Project overview
├── main.py                            ← Orchestrates entire pipeline
├── requirements.txt                   ← Python dependencies
├── docker-compose.yml                 ← Docker configuration
│
├── data_ingestion/
│   ├── load_data.py                   ← Reads CSV files
│   ├── clean_data.py                  ← Normalizes and validates data
│   └── __init__.py
│   See: README_data_ingestion.md
│
├── signal_processing/
│   ├── accelerometer_analysis.py      ← Detects harsh braking/acceleration
│   ├── audio_analysis.py              ← Detects loud noises
│   ├── event_fusion.py                ← Combines signals with confidence
│   └── __init__.py
│   See: README_signal_processing.md
│
├── earnings_forecast/
│   ├── velocity_model.py              ← Calculates $/hour with smoothing
│   ├── goal_prediction.py             ← Predicts goal achievement
│   └── __init__.py
│   See: README_earnings_forecast.md
│
├── processing/
│   ├── event_logger.py                ← Creates flagged_moments.csv
│   ├── trip_summary.py                ← Creates trip_summaries.csv
│   └── __init__.py
│   See: README_processing.md
│
├── utils/
│   ├── config.py                      ← All configuration parameters
│   ├── logger.py                      ← Logging utilities
│   ├── helpers.py                     ← Helper functions
│   └── __init__.py
│   See: README_utils.md
│
├── dashboard/
│   ├── app.py                         ← Main Streamlit app
│   ├── pages/
│   │   ├── 1_🏠_Dashboard.py          ← Overview page
│   │   ├── 2_📊_Performance_Analysis.py ← Individual driver analysis
│   │   ├── 3_🏆_Leaderboard.py         ← Rankings
│   │   ├── 4_👥_Driver_Comparison.py   ← Compare drivers
│   │   ├── 5_🔍_Driver_Details.py      ← Full driver profile
│   │   ├── 6_⚡_Event_Patterns.py       ← Event trends
│   │   └── 7_💎_Earnings_Trends.py     ← Financial analysis
│   └── __init__.py
│   See: README_dashboard.md
│
├── docs/
│   ├── ARCHITECTURE.md                ← System design overview
│   ├── design_document.md             ← Design decisions & rationale
│   ├── progress_log.md                ← Status and roadmap
│   └── __init__.py
│   See: README_docs.md
│
├── outputs/
│   ├── flagged_moments.csv            ← All detected events
│   ├── trip_summaries.csv             ← Trip metrics
│   └── pipeline_summary.txt           ← Execution log
│
└── READMES/                           ← THIS FOLDER
    ├── 00_MASTER_README.md            ← You are here
    ├── CODE_EXPLANATIONS.md           ← Line-by-line analysis
    ├── README_data_ingestion.md
    ├── README_signal_processing.md
    ├── README_earnings_forecast.md
    ├── README_processing.md
    ├── README_utils.md
    ├── README_dashboard.md
    └── README_docs.md
```

---

## **🔄 Data Flow Example: Real Trip**

Let's trace a single trip through Driver Pulse:

### **Scenario: Driver Sarah starts a trip Friday 3 PM**

#### **Stage 1: Data Ingestion**
```
Raw CSV row:
  driver_id: sarah_123
  trip_id: trip_abc
  start_time: 2024-03-15 15:00:00
  earnings: $35.20
  accelerometer: [0.5, 0.4, -1.8, 0.3, ...]  ← Raw sensor readings
  audio: [60, 65, 75, 68, ...]               ← Raw noise levels

DataLoader processes:
  ✅ Validates: timestamps exist, earnings > 0, sensor ranges valid
  ✅ Converts: timestamps to datetime, earnings to float
  ✅ Normalizes: accelerometer in g-force units
  
Result: Clean trip_abc data ready for analysis
```

#### **Stage 2: Signal Processing**
```
Accelerometer readings: [0.5, 0.4, -1.8, 0.3, 0.2]
                         time: 15:00, 15:05, 15:10, 15:15, 15:20

Harsh brake at 15:10?
  Raw value: -1.8 g-force
  Threshold: < -2.0 g-force
  Result: Not quite harsh (would need -2.1 or lower) ✗

But filtering might have smoothed it:
  Median filter: [0.4, 0.4, -0.4, 0.3, ...]  ← Outer spikes smoothed
  Savitzky-Golay: [0.5, 0.3, -1.7, 0.2, ...]  ← Preserved sharp change
  EMA: [0.5, 0.45, -0.8, -0.2, ...]            ← Weighted recent values

After 3-stage filtering:
  Peak identified: -1.9 g-force (approximately harsh)
  Confidence: 0.85 (85% confident this is harsh braking)
  
Audio at same time: [60, 65, 75, 68, ...]
  Spike at 15:10: 75 dB
  Threshold: > 80 dB
  Result: Loud but not extreme ✓
  Confidence: 0.60 (60% confident this is event)

Event created:
  Type: "Potential harsh brake"
  Timestamp: 2024-03-15 15:10:00
  Accelerometer confidence: 85%
  Audio confidence: 60%
```

#### **Stage 3: Event Fusion**
```
Two signals detected at same time:
  1. Accelerometer: "Harsh brake" (confidence 0.85)
  2. Audio: "Loud sound" (confidence 0.60)
  
Are they related?
  Coincidence window: 5 seconds
  Time difference: 0 seconds (same timestamp)
  Result: Related ✓
  
Fused confidence:
  = 0.6 × 0.85 + 0.4 × 0.60
  = 0.51 + 0.24
  = 0.75 (75%)
  
Confidence high enough?
  Threshold: > 0.5
  Result: Yes ✓
  
Final event:
  Type: "Harsh braking"
  Confidence: 75%
  Fused from: Accelerometer + Audio
  Causes stress score: -0.5
```

#### **Stage 4: Earnings Forecast**
```
Trip total earnings: $35.20
Trip duration: 45 minutes (0.75 hours)
Current velocity: $35.20 / 0.75 = $46.93/hr

Rolling window average:
  Last 4 hours of earnings: $95
  Hours: 4.0
  Velocity: $95 / 4.0 = $23.75/hr
  
Goal: Earn $500/week
Days in week: 7
Hours per day: 8
Target velocity: $500 / 56 = $8.93/hr
Sarah's actual: $23.75/hr
Progress: $23.75 / $8.93 = 266% (exceeding goal!)
Status: ON_TRACK ✓

Forecast (next 8 hours):
  If Sarah continues at $23.75/hr for 8 more hours
  She'll earn: $23.75 × 8 = $190
  Weekly total: $95 (past) + $190 (forecast) = $285
  Status: Will reach $500 goal by week end ✓
```

#### **Stage 5: Output Generation**
```
flagged_moments.csv adds row:
  trip_id, driver_id, timestamp, event_type, severity, confidence, details
  trip_abc, sarah_123, 2024-03-15 15:10:00, harsh_brake, HIGH, 0.75, "..."

trip_summaries.csv adds row:
  trip_id, driver_id, num_harsh_events, num_audio_events, stress_score, safety_rating, recommendation
  trip_abc, sarah_123, 1, 0, 9.5 (10 - 1×0.5), EXCELLENT, "None - excellent driving"
```

#### **Stage 6: Dashboard Display**
```
Driver Details page for Sarah:
  ✓ Shows trip_abc in "Recent trips" table
  ✓ Displays 1 harsh braking event at 15:10
  ✓ Shows stress score: 9.5/10 (Excellent)
  ✓ Shows velocity: $23.75/hr upward trend
  ✓ Shows goal: 266% progress on track

Performance Analysis page:
  ✓ Adds data point to Sarah's velocity trend line
  ✓ Updates "Events this week" (now 1 harsh brake for Sarah)
  ✓ Updates safety metrics

Leaderboard:
  ✓ Sarah moves up in velocity rankings
  ✓ Safety score stays excellent
```

#### **Stage 7: User Action**
```
Sarah checks dashboard:
  "My velocity is $23.75/hour, way above my $500/week goal"
  "1 harsh braking event today - need to be more careful"
  "Safety rating: Excellent - keep it up!"
  
Sarah's decisions:
  ✓ Continues driving confidently (exceeding goals)
  ⚠️ Remembers to be smooth around 15:10 time slot (if it recurs)
  ✓ Sees she's ranked #2 on leaderboard (motivated)
```

---

## **🔑 Key Algorithms Explained Simply**

### **1. Three-Stage Filtering (with example)**
```
Raw sensor data: [0.5, 0.4, -1.8, 0.3]

Think of it like reading someone's mood:
  Angry comment → Don't overreact (Median filter: smooth spikes)
  Sarcasm → Preserve intent (Savitzky-Golay: keep true changes)
  Recent mood matters most (EMA: weight recent data more)

Stage 1 (Median): Replace each value with median of neighbors
  Input:  [0.5, 0.4, -1.8, 0.3]
  Output: [0.5, 0.4, -0.4, 0.3]  ← -1.8 was outlier, now -0.4

Stage 2 (Savitzky-Golay): Polynomial smoothing (keeps edges)
  Input:  [0.5, 0.4, -0.4, 0.3]
  Output: [0.5, 0.3, -0.8, 0.2]  ← Smooth but keep the -0.8 valley

Stage 3 (EMA): Weight formula [0.7 × new + 0.3 × old]
  Previous EMA: 0.4
  New value: -0.8
  Output: 0.7 × (-0.8) + 0.3 × 0.4 = -0.44  ← Recent data weighted more
```

### **2. Event Fusion (with example)**
```
Accelerometer detected: harsh brake (confidence 0.85)
Audio detected: loud noise (confidence 0.60)
At same time? (within 5 seconds): Yes

Are events related? Possibly (probably same incident)

Combine confidence:
  = Weight_accel × Conf_accel + Weight_audio × Conf_audio
  = 0.6 × 0.85 + 0.4 × 0.60
  = 0.51 + 0.24
  = 0.75

Final event: "Harsh braking" (confidence 75%)
  Better than either signal alone!
```

### **3. Rolling Window Velocity (with example)**
```
Trip timestamps and earnings:
  10:00 AM: $20 (2 hours work)
  12:00 PM: $30 (2 hours work)
  2:00 PM: $25 (2 hours work)

4-hour rolling window:
  Window 1 (10 AM - 2 PM): $20+$30+$25 = $75 / 4 = $18.75/hr
  Window 2 (12 PM - 4 PM): $30+$25+$X = depends on next earnings
  
Advantage: Shows velocity changes smoothly
  vs fixed "8 AM-12 PM" blocks that create artificial jumps
```

---

## **📊 Output Files Reference**

### **flagged_moments.csv**
```
Columns:
  - trip_id: Which trip
  - driver_id: Which driver  
  - timestamp: When event happened
  - event_type: "harsh_brake", "loud_noise", "rapid_accel", etc.
  - severity: LOW, MEDIUM, HIGH
  - confidence: 0-1 (0.75 = 75% confident)
  - details: Extra info

Example rows:
  trip_abc,sarah_123,2024-03-15 15:10:00,harsh_brake,HIGH,0.75,"Deceleration: -1.9g"
  trip_abc,sarah_123,2024-03-15 15:10:05,audio_spike,MEDIUM,0.60,"Noise: 75dB"
  trip_xyz,mike_456,2024-03-15 16:20:00,rapid_accel,MEDIUM,0.68,"Acceleration: 2.1g"
```

### **trip_summaries.csv**
```
Columns:
  - trip_id, driver_id, start_time, end_time
  - num_harsh_events, num_audio_events, num_fused_events
  - stress_score (0-10 scale)
  - safety_rating (text: Excellent/Good/Average/Poor/Dangerous)
  - recommendation (actionable tip)

Example rows:
  trip_abc,sarah_123,2024-03-15 15:00:00,2024-03-15 15:45:00,1,0,0,9.5,EXCELLENT,"None - Keep up great driving!"
  trip_xyz,mike_456,2024-03-15 16:20:00,2024-03-15 17:05:00,3,2,2,6.2,AVERAGE,"Reduce harsh braking (3 events)"
```

---

## **🎓 Learning Resources by Topic**

### **"How do algorithms detect events?"**
→ [README_signal_processing.md](README_signal_processing.md) - 3-stage filtering explained

### **"How does the app know I earned $500?"**
→ [README_earnings_forecast.md](README_earnings_forecast.md) - Velocity calculation

### **"What does 'confidence score' mean?"**
→ [CODE_EXPLANATIONS.md](CODE_EXPLANATIONS.md) - event_fusion.py section

### **"Why is harsh braking < -2.0g?"**
→ [README_utils.md](README_utils.md) - Configuration section

### **"How do I add a new chart to the dashboard?"**
→ [README_dashboard.md](README_dashboard.md) - Extend section + [CODE_EXPLANATIONS.md](CODE_EXPLANATIONS.md)

### **"What's the project's next phase?"**
→ [README_docs.md](README_docs.md) - progress_log.md section

---

## **🆘 Troubleshooting Guide**

### **"Why am I not seeing recommendations?"**
1. Check: [README_processing.md](README_processing.md) - Recommendation rules
2. Check: Are you meeting thresholds? (need 2+ harsh events for recommendation)

### **"Why is my velocity so jumpy?"**
1. Check: [README_earnings_forecast.md](README_earnings_forecast.md) - Rolling window section
2. Try: Scroll right to see 4-hour average (longer term)

### **"Why was my event not detected?"**
1. Check: [README_signal_processing.md](README_signal_processing.md) - Thresholds
2. Check: [README_utils.md](README_utils.md) - Configuration values
3. Check: Is event below detection threshold?

### **"How reliable are these detections?"**
1. Read: [README_signal_processing.md](README_signal_processing.md) - Confidence scoring
2. Each event shows: "75% confident this is harsh braking"

### **"Can I change what counts as harsh braking?"**
1. Read: [README_utils.md](README_utils.md) - Configuration section
2. File: `utils/config.py` line `HARSH_BRAKE_THRESHOLD = -2.0`
3. Change to: `HARSH_BRAKE_THRESHOLD = -1.8` (more sensitive)

---

## **🚀 Getting Started**

### **To run the pipeline:**
```bash
python main.py
```
see: [CODE_EXPLANATIONS.md](CODE_EXPLANATIONS.md) - main.py section

### **To start the dashboard:**
```bash
streamlit run dashboard/app.py
```
see: [README_dashboard.md](README_dashboard.md)

### **To understand the data flow:**
1. [README_docs.md](README_docs.md) - ARCHITECTURE.md section
2. [README_data_ingestion.md](README_data_ingestion.md) - Input stage
3. [README_signal_processing.md](README_signal_processing.md) - Processing stages

---

## **📋 Complete Reading Checklist**

Use this to track your documentation progress:

- [ ] This file: 00_MASTER_README.md (10 min)
- [ ] [README_docs.md](README_docs.md) - Architecture & design (15 min)
- [ ] [README_data_ingestion.md](README_data_ingestion.md) - Input pipeline (15 min)
- [ ] [README_signal_processing.md](README_signal_processing.md) - Event detection (20 min)
- [ ] [README_earnings_forecast.md](README_earnings_forecast.md) - Velocity & goals (15 min)
- [ ] [README_processing.md](README_processing.md) - Output generation (15 min)
- [ ] [README_utils.md](README_utils.md) - Configuration & helpers (15 min)
- [ ] [README_dashboard.md](README_dashboard.md) - User interface (20 min)
- [ ] [CODE_EXPLANATIONS.md](CODE_EXPLANATIONS.md) - Deep code analysis (60 min)

**Total time: ~3 hours for complete understanding**

Pick and choose based on your needs!

---

## **✅ Success - You Should Now Understand**

After reading relevant documentation:

- ✅ **System flow:** How data goes from input → processing → output
- ✅ **Algorithms:** Why 3-stage filtering, how fusion works
- ✅ **Architecture:** Which module does what
- ✅ **Outputs:** What flagged_moments.csv and trip_summaries.csv contain
- ✅ **Dashboard:** All 7 pages and their purpose
- ✅ **Configuration:** How to change thresholds
- ✅ **Design decisions:** Why specific technologies/algorithms chosen
- ✅ **Troubleshooting:** Where to look when something doesn't work

---

## **💬 Questions?**

| Question Type | See Document |
|---|---|
| How does [algorithm] work? | CODE_EXPLANATIONS.md |
| Why did we choose [technology]? | README_docs.md |
| Where do I add [new feature]? | Relevant README + CODE_EXPLANATIONS.md |
| What does [output field] mean? | Relevant README (data flow example) |
| How do I run [component]? | Relevant README |
| Why is [threshold] set to [value]? | README_utils.md (Configuration) |

---

**Last Updated:** March 2024  
**Documentation Version:** 1.0  
**Driver Pulse Version:** 1.0.0  

---

## **📁 Files in READMES Folder**

```
READMES/
├── 00_MASTER_README.md              ← Start here (you are reading this)
├── CODE_EXPLANATIONS.md              ← Line-by-line code analysis
├── README_data_ingestion.md          ← Data loading & validation
├── README_signal_processing.md       ← Sensor analysis algorithms
├── README_earnings_forecast.md       ← Velocity & goal prediction
├── README_processing.md              ← Event logging & trip summary
├── README_utils.md                   ← Configuration & utilities
├── README_dashboard.md               ← Web interface
└── README_docs.md                    ← Architecture & design
```

**Next steps:** Choose your learning path from the "Quick Start" section above!
