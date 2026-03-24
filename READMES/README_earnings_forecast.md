# 📁 earnings_forecast/ — Earnings Analysis & Goal Prediction

## **📌 Folder Purpose**

This folder analyzes driver earnings and predicts goal achievement:
- **Velocity calculation** → How much $ per hour is driver earning NOW?
- **Earnings forecasting** → What will driver earn in next 8 hours?
- **Goal prediction** → Will driver hit their daily $200 goal?
- **Velocity modeling** → Build statistical models of earning patterns

**Know the earning pace. Predict the future.**

---

## **📂 Files in This Folder**

### **1. `velocity_model.py`**
- **Purpose:** Calculate real-time earning velocity ($/hour)
- **Inputs:** Earnings history (timestamp, amount), trip data
- **Outputs:** $/hour metrics, forecasts, velocity trends
- **Key class:** `EarningsVelocityModel`
- **Main methods:**
  - `calculate_earnings_velocity()` → Calculate rolling $/hour
  - `build_velocity_models()` → Create predictive models per driver
  - `forecast_earnings()` → Predict next 8 hours earnings
  - `calculate_velocity_metrics()` → Summary stats (min, max, avg velocity)

### **2. `goal_prediction.py`**
- **Purpose:** Predict if driver will hit daily earnings goal
- **Inputs:** Driver goals, velocity metrics, forecasts
- **Outputs:** Goal status (ON_TRACK, AT_RISK, MISSED), completion time
- **Key class:** `GoalPredictor` and `GoalStatus` enum
- **Main methods:**
  - `predict_goal_achievement()` → Main prediction method
  - `_predict_single_driver_goal()` → Per-driver logic
  - `_calculate_probability()` → Confidence calculation

### **3. `__init__.py`**
- Makes this a Python package

---

## **⚙️ Overall Functionality**

### **What does this folder do?**

**Input:** Earnings history + driver goals
```
Earnings log:
  10:00 → $25 earned
  10:30 → $30 earned
  11:00 → $35 earned
  11:30 → $32 earned
  12:00 → $28 earned

Driver goal: $200 daily
Typical workday: 8 hours
```

**Process:**
1. Calculate cumulative earnings over time
2. Calculate $/hour using rolling 4-hour window
3. Smooth velocity to remove jitter
4. Build predictive model for this driver
5. Forecast: "At current pace, when will you reach $200?"
6. Predict status: ON_TRACK (90% likely) or AT_RISK (60% likely)?

**Output:** Predictions and recommendations
```
Current earnings: $120 (at 12:00 PM)
Current velocity: $72/hour (smoothed)
Estimated completion time: 1:07 PM
Status: AT_RISK ⚠️ (76% likely to hit goal)
Recommendation: "Need $80 more. Increase pace or work past 1 PM"
```

---

## **🔗 Dependencies**

### **This folder depends on:**
- **`data_ingestion/`** → Provides clean earnings data
- **`signal_processing/`** → (Optional) Can use events to adjust models
- **`utils/config.py`** → Gets parameters (VELOCITY_WINDOW_HOURS, etc.)
- **External libraries:**
  - `sklearn.linear_model` → Linear regression for models
  - `sklearn.preprocessing` → Data scaling
  - `numpy` → NumericalComputations
  - `pandas` → DataFrames

### **This folder is used by:**
- **`main.py`** → Calls for earnings analysis  
- **`processing/trip_summary.py`** → Uses forecasts for trip analysis
- **`dashboard/app.py`** → Displays earnings metrics and goal status

---

## **🔄 Flow Inside Folder**

### **Example: Calculate Earning Velocity**

```
Earnings log (500 entries over 7 days):
  Day 1, 8 AM: $25
  Day 1, 8 AM: $22
  Day 1, 8:30 AM: $30
  Day 1, 9 AM: $35
  ... (continues)

STEP 1: Filter by driver
  Get only driver_001's earnings
  → 50 entries (roughly 1 week)

STEP 2: Sort chronologically
  [oldest] → [newest]
  First: 8 AM Monday
  Last: 6 PM Sunday

STEP 3: Calculate cumulative earnings
  [25] → [47] → [77] → [112] → ... → [850 total]
  cumsum() means running total

STEP 4: Calculate elapsed hours
  8 AM Monday: 0 hours
  9 AM Monday: 1 hour
  10 AM Monday: 2 hours
  5 PM Monday: 9 hours
  8 AM Tuesday: 24 hours
  
STEP 5: Calculate ROLLING $/HOUR (4-hour window)
  At 12 PM Friday (looking back 4 hours to 8 AM):
    Earned from 8-12 AM: $120
    Time: 4 hours
    Velocity = $120 / 4 = $30/hour
    
  At 1 PM Friday (looking back 4 hours to 9 AM):
    Earned from 9 AM-1 PM: $132
    Time: 4 hours
    Velocity = $132 / 4 = $33/hour
    
  At 2 PM Friday (looking back 4 hours to 10 AM):
    Earned from 10 AM-2 PM: $125
    Time: 4 hours
    Velocity = $125 / 4 = $31.25/hour

Raw velocities: [30, 33, 31.25, ...]
(but these jump around!)

STEP 6: Smooth velocity
  Apply 3-sample rolling average
  [30, 33, 31.25] → [31.4, 31.4, ...]
  
  Also apply EMA (exponential weighting):
  - Recent samples more important
  - Older samples less important
  
  Final smoothed: [$31]/hour

OUTPUT:
  earnings_per_hour_smooth = $31/hour
  → Driver sees "Current pace: $31/hour"
```

### **Example: Predict Goal Achievement**

```
Current state (2 PM):
  Current earnings: $120
  Daily goal: $200
  Needed: $80 more
  Current velocity: $31/hour (smoothed)

PREDICTION:
  Time needed = $80 / $31/hour = 2.58 hours ≈ 2:35 PM
  
  But need to account for:
  1. Velocity might change (built model)
  2. Typical workday ends at 6 PM (4 hours left)
  3. Driver's skill level
  4. Traffic patterns at different times
  
  Calculation:
    Base completion time: 2:35 PM
    Confidence: 
      - Model says: 90% likely at current pace
      - But velocity volatile: -10% confidence
      - Driver is good: +5% confidence
      - Net: 85% confidence
    
    Status:
      If confidence >= 80%: ON_TRACK ✓
      If confidence 50-79%: AT_RISK ⚠️
      If confidence < 50%: LIKELY_MISSED ✗

OUTPUT:
  {
    'driver_id': 'driver_001',
    'current_earnings': 120,
    'daily_goal': 200,
    'current_velocity': 31,
    'achievement_probability': 0.85,
    'estimated_completion_time': '2:35 PM',
    'status': 'ON_TRACK',
    'recommendation': 'Good pace! You\'re on track. Keep it up!'
  }
```

---

## **📊 Key Metrics**

### **Earned Velocity**
```
Definition: $ earned per hour
Calculation: earnings_in_period / hours_in_period
Examples:
  $100 earned in 3 hours = $33/hour
  $160 earned in 8 hours = $20/hour
  $240 earned in 5 hours = $48/hour

Why smoothed?
  Raw: [20, 45, 18, 52, 15, 48]  ← Jumpy, unreliable
  Smooth: [33, 35, 34, 35, 34]   ← Stable estimate
```

### **Goal Achievement Probability**
```
Factors considered:
  1. Current earnings vs goal (how far behind/ahead?)
  2. Current velocity (how fast earning?)
  3. Time remaining (how much time to work?)
  4. Driver skill (adjustment based on history)
  5. Time of day (peak hours have different velocity)

Calculation:
  P(success) = base_rate × velocity_factor × time_factor × skill_factor
  
Example:
  Base: 50% (could go either way)
  Velocity: 1.2× (earning faster than average)
  Time: 0.9× (less time than usual today)
  Skill: 1.1× (driver historically good)
  
  Final: 50% × 1.2 × 0.9 × 1.1 = 59% → AT_RISK ⚠️
```

---

## **🔄 Workflow**

### **Velocity Model Workflow**
```
Driver_001 earnings log (500 records)
    ↓
Group by driver_id
    ↓
Sort by timestamp (oldest first)
    ↓
Calculate cumulative earnings
    ↓
Calculate elapsed hours
    ↓
For each time point:
  - Get earnings from last 4 hours
  - Get time from last 4 hours
  - Calculate: earnings ÷ time = $/hour
    ↓
Apply rolling average (smooth)
    ↓
Apply EMA (exponential weighted)
    ↓
Output: earnings_per_hour_smooth for each driver
    ↓
Build linear regression model:
  X = time
  Y = velocity
  → Model learns trend
    ↓
Use model to forecast:
  If current pattern continues,
  next 8 hours will earn $X
```

### **Goal Prediction Workflow**
```
Driver goals (daily_goal for each driver)
    ↓
Merge with velocity metrics
    ↓
Merge with forecasts
    ↓
For each driver:
  Calculate:
    - Progress % = current_earnings / daily_goal
    - Time to complete = (goal - current) / velocity
    - Confidence = base_model(...all factors...)
    ↓
  Classify status:
    if confidence >= 80%: ON_TRACK ✓
    if 50 <= confidence < 80%: AT_RISK ⚠️
    if confidence < 50%: LIKELY_MISSED ✗
    if current_earnings >= goal: ACHIEVED ✓✓
    ↓
  Generate recommendation:
    if ON_TRACK: "Keep it up!"
    if AT_RISK: "Need to increase pace"
    if MISSED: "Consider extending shift"
    ↓
  Return prediction object
```

---

## **📝 Important Design Decisions**

### **1. 4-Hour Rolling Window**
```
Why not 1-hour? Too jittery
Why not all-day? Doesn't reflect current pace
4 hours = good balance (usually 40-50 data points, recent but stable)
```

### **2. Smoothing with EMA**
```
Why EMA instead of simple average?
  Simple: [25, 26, 27] → avg = 26
  EMA: Weight recent more:
    27×0.3 + 26×0.2 + 25×0.5 = 25.8
    (Recent sample has 30% weight)
Result: Recent changes visible but stable
```

### **3. Cold Start Problem**
```
New driver in first hour—no velocity yet
Solution: Use COLD_START_VELOCITY = $15/hour
After data accumulates, replace with real velocity
```

### **4. Minimum Data Points**
```
Need at least MIN_DATA_POINTS = 5 to build model
Why? 1-2 points = no pattern, unreliable
5 points = can see trend
```

### **5. Confidence Thresholds**
```
ON_TRACK: >= 80%      (Very likely to succeed)
AT_RISK:  50-79%      (Needs attention, possible failure)
MISSED:   < 50%       (Unlikely to succeed)

Why these values?
  80% = Industry standard for "confident"
  50% = "Coin flip" / risky
```

---

## **⚠️ Common Issues & Solutions**

### **Issue: "All drivers show 0 velocity"**
**Solution:** Check earnings data has actual amounts. If all entries are 0 or 1, data isn't real earnings.

### **Issue: "Velocity fluctuates wildly"**
**Solution:** Normal in early hours. Increase smoothing window size or wait for more data.

### **Issue: "Everyone predicted as LIKELY_MISSED"**
**Solution:** Daily goals probably too high for earning conditions. Or check velocity calculation—might be off by 10x.

### **Issue: "Forecasts unrealistic (e.g., $10,000 in 8 hours)"**
**Solution:** Linear model extrapolation. Add constraints (max velocity = $100/hour) or use more conservative model.

---

## **🔧 How to Extend**

### **Add peak hour bonus:**
1. Detect peak hours (10-12 AM, 5-7 PM)
2. Apply 1.5× multiplier to velocity during peak
3. Use adjusted velocity for forecasting

### **Add traffic modeling:**
1. Get real-time traffic data
2. Adjust velocity prediction based on congestion
3. More pessimistic forecast during heavy traffic

### **Add skill-based adjustment:**
1. Calculate driver's historical velocity trends
2. Adjust predictions based on experience level
3. Veteran drivers = more stable, reliable forecasts

---

## **✅ Success Criteria**

This folder works well if:
- ✅ Velocity not jumping between 0, 100, 0 (smooth curves)
- ✅ Velocity decreases end of day (fatigue, fewer rides available)
- ✅ Velocity increases during peak hours (more demand)
- ✅ On-track drivers complete goals (validation)
- ✅ At-risk drivers eventually succeed or fail (predictions accurate)
- ✅ Confidence scores between 30-99% (not all 100% or 0%)

---

## **📚 Key Concepts**

| Term | Definition |
|------|-----------|
| Velocity | $/hour earning rate |
| Rolling window | Look at last N hours/samples |
| EMA | Exponential weighted average (recent data weighted more) |
| Confidence | Probability prediction is correct (0-1) |
| Forecast | Predict future based on current trend |
| Baseline | Default value when no data yet |
| Smoothing | Remove jitter, see underlying trend |
