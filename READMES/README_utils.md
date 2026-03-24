# 📁 utils/ — Configuration, Logging & Helpers

## **📌 Folder Purpose**

This folder provides shared utilities used across all modules:
- **Configuration management** → All tunable parameters in one place
- **Logging & debugging** → Track execution and errors
- **Helper functions** → Common utilities (time calculations, plotting, etc.)
- **Sample data generation** → Create test data for development

**Shared tools that everyone uses.**

---

## **📂 Files in This Folder**

### **1. `config.py`**
- **Purpose:** Central configuration file with all system parameters
- **Contains:**
  - Thresholds (HARSH_BRAKE_THRESHOLD = -2.0, etc.)
  - Paths (DATA_DIR, OUTPUT_DIR)
  - Signal processing parameters (SAMPLING_RATE, window sizes)
  - Event fusion rules (COINCIDENCE_WINDOW_SECONDS)
  - Earnings parameters (VELOCITY_WINDOW_HOURS, COLD_START_VELOCITY)
- **Key class:** `DriverPulseConfig`
- **Usage:** `from utils.config import config`

### **2. `logger.py`**
- **Purpose:** Centralized logging for debugging and monitoring
- **Provides:** Log messages with timestamps and severity levels
- **Levels:** DEBUG, INFO, WARNING, ERROR, CRITICAL
- **Key class:** Logger
- **Usage:** `from utils.logger import get_logger`

### **3. `helpers.py`**
- **Purpose:** Reusable utility functions
- **Functions:**
  - `setup_plotting_style()` → Configure matplotlib
  - `calculate_time_statistics()` → Summary stats for timestamps
  - `create_time_bins()` → Group data by time period
  - `smooth_time_series()` → Apply smoothing (rolling, EMA, Savitzky-Golay)
  - `detect_outliers_iqr()` → Find unusual values
  - `calculate_percentile_ranks()` → Rank data by percentiles
  - `create_confidence_intervals()` → Statistical confidence bounds
  - `load_sample_data_config()` → Load test data configuration

### **4. `__init__.py`**
- Makes this a Python package

---

## **⚙️ Overall Functionality**

### **What does this folder do?**

**Problem:** Without this folder...
- Thresholds scattered in multiple files
- Logging inconsistent
- Common functions duplicated
- Hard to update settings globally

**Solution:** This folder provides
- **One config file** → Change setting in one place, affects everywhere
- **Reusable functions** → Write once, use many times
- **Consistent logging** → Track what happens
- **Better maintainability** → Easy to modify

### **Example: Changing a Threshold**

```
Without utils:
  accelerometer_analysis.py: HARSH_BRAKE_THRESHOLD = -2.0
  audio_analysis.py: Some other threshold = 80
  event_fusion.py: Some threshold = 5.0
  
  To change braking threshold: EDIT 3 FILES ❌
  Risk: Introduce bugs, forget a file, inconsistent values

With utils/config.py:
  config.py:
    HARSH_BRAKE_THRESHOLD = -2.0
    NOISE_SPIKE_THRESHOLD = 80
    COINCIDENCE_WINDOW_SECONDS = 5.0
  
  All files use:
    from utils.config import config
    threshold = config['HARSH_BRAKE_THRESHOLD']
  
  To change: EDIT 1 FILE ✅
  All modules automatically get new value
```

---

## **🔗 Dependencies**

### **This folder depends on:**
- External libraries:
  - `os`, `sys`, `pathlib` → File/path operations
  - `datetime` → Date/time
  - `logging` → Python's built-in logging
  - `matplotlib`, `seaborn`, `plotly` → Plotting
  - `scipy.signal` → Signal processing (for smoothing)
  - `sklearn.preprocessing` → Data normalization

### **This folder is used by:**
- **Every other module** uses config.py and helpers.py
- `data_ingestion/` → Uses config for thresholds
- `signal_processing/` → Uses config for thresholds and parameters
- `earnings_forecast/` → Uses config for window sizes
- `processing/` → Uses helpers for output formatting
- `dashboard/` → Uses helpers for plotting

---

## **🔄 Configuration Reference**

### **Project Metadata**
```python
NAME = "Driver Pulse"
VERSION = "1.0.0"
AUTHOR = "Team Velocity"
CREATED_DATE = "2024-03-10"
```

### **Accelerometer Thresholds (g-force)**
```python
HARSH_BRAKE_THRESHOLD = -2.0  # Below this = harsh braking
HARSH_ACCEL_THRESHOLD = 2.0   # Above this = harsh acceleration
MODERATE_BRAKE_THRESHOLD = -1.5
MODERATE_ACCEL_THRESHOLD = 1.5
EXTREME_ACCEL_THRESHOLD = 3.0
```

### **Audio Thresholds (decibels)**
```python
NOISE_SPIKE_THRESHOLD = 80      # Sudden loud sound
SUSTAINED_HIGH_THRESHOLD = 70   # Continuously loud
EXTREME_NOISE_THRESHOLD = 90    # Very loud
NORMAL_NOISE_THRESHOLD = 60     # Baseline/normal
```

### **Signal Processing**
```python
SAMPLING_RATE = 10           # Accelerometer samples per second
ROLLING_WINDOW_SIZE = 5      # Look at 5 samples at a time
MIN_EVENT_DURATION = 0.5     # Events must last at least 0.5 sec
SAVITZKY_GOLAY_WINDOW = 11   # Window size for Savitzky-Golay filter
SAVITZKY_GOLAY_POLYORDER = 3 # Polynomial order for smoothing
```

### **Event Fusion**
```python
COINCIDENCE_WINDOW_SECONDS = 5.0    # Events within 5 sec = related
MIN_FUSION_CONFIDENCE = 0.5          # Need >= 50% confidence
SIGNAL_WEIGHTS = {
    'accelerometer': 0.6,  # Trust accelerometer 60%
    'audio': 0.4          # Trust audio 40%
}
HIGH_STRESS_THRESHOLD = 0.8
MEDIUM_STRESS_THRESHOLD = 0.6
```

### **Earnings Velocity**
```python
MIN_HOURS_FOR_VELOCITY = 2.0        # Need 2+ hours to calculate
VELOCITY_WINDOW_HOURS = 4.0         # Look at last 4 hours
COLD_START_VELOCITY = 15.0          # Default for new drivers ($/hr)
FORECAST_HORIZON_HOURS = 8.0        # Predict next 8 hours
MIN_DATA_POINTS = 5                 # Need 5 data points for model
TIME_BIN_MINUTES = 15               # Group earnings by 15-min bins
```

---

## **📝 Helper Functions Examples**

### **smooth_time_series()**
```python
# Example: Smooth noisy $/hour velocity

data = [20, 45, 18, 52, 15, 48, 35]  # Jumpy raw velocity
smoothed = smooth_time_series(data, window=3, method='rolling')
→ [32.3, 35.0, 28.3, 38.3, 33.0]

Advantages:
  - Removes jitter
  - Shows underlying trend
  - Driver sees stable metric
```

### **detect_outliers_iqr()**
```python
# Example: Find broken sensor readings

accelerations = [0.5, 0.6, 0.4, 999, 0.5, 0.6]
# 999 = clearly broken sensor

outliers = detect_outliers_iqr(accelerations, multiplier=1.5)
→ [False, False, False, True, False, False]

Remove outliers:
  clean_data = data[~outliers]
  → [0.5, 0.6, 0.4, 0.5, 0.6]
```

### **create_time_bins()**
```python
# Example: Group earnings by 15-minute intervals

timestamps = [10:00, 10:05, 10:12, 10:25, 10:30, ...]
bins = create_time_bins(timestamps, bin_size_minutes=15)
→ [10:00, 10:00, 10:00, 10:15, 10:30, ...]

Now can aggregate:
  10:00-10:15 bin: $25 + $30 = $55
  10:15-10:30 bin: $35 + $32 = $67
  → Better for calculating $/hour
```

---

## **🔧 How to Extend**

### **Add new configuration:**
1. Open `config.py`
2. Add new constant to class
3. All modules automatically see it

```python
# Example: Add weather thresholds
WEATHER_RAIN_VELOCITY_MULTIPLIER = 0.8  # Earn 20% less in rain
MAX_SAFE_WIND_SPEED = 50  # km/h
```

### **Add new helper function:**
1. Open `helpers.py`
2. Write function with clear docstring
3. Other modules can import it

```python
def calculate_route_efficiency(distance, time, earnings):
    """Calculate efficiency of trip."""
    $/km = earnings / distance
    return $/km
```

### **Add logging:**
1. Import logger
2. Call logging methods

```python
from utils.logger import get_logger
logger = get_logger(__name__)
logger.info(f"Processing {len(df)} trips")
logger.warning(f"Found {n_outliers} outliers")
logger.error("Data validation failed!")
```

---

## **⚠️ Common Issues & Solutions**

### **Issue: "Can't find config file"**
**Solution:** Import is `from utils.config import config`, not `from config import config`

### **Issue: "Changed config.py but change didn't take effect"**
**Solution:** Need to restart Python. Changes don't reload automatically in running script.

### **Issue: "Different thresholds in different files"**
**Solution:** Common mistake! Always import from config.py, never hardcode thresholds in other files.

### **Issue: "My smoothing is too aggressive, event is lost"**
**Solution:** Reduce window size. Change ROLLING_WINDOW_SIZE from 11 to 5.

---

## **✅ Success Criteria**

This folder works well if:
- ✅ All threshold values in ONE place (config.py)
- ✅ All modules import from utils, not hardcoding values
- ✅ Adding/changing parameter is 1-file edit
- ✅ Helper functions are generic and reusable
- ✅ Logging shows clear execution flow
- ✅ Sample data generation creates realistic test cases

---

## **📚 Key Concepts**

| Concept | Explanation |
|---------|-------------|
| Configuration | Tunable parameters that change behavior |
| Centralized config | One file for all settings (not scattered) |
| Threshold | Boundary value (above/below = different behavior) |
| Logging | Recording what program does for debugging |
| Helper function | Reusable utility (time_bins, smoothing, etc.) |
| IQR (Interquartile Range) | Statistical method to detect outliers |
| EMA | Exponential Moving Average (weights recent data more) |

---

## **🔗 Integration Map**

```
config.py (all thresholds)
    ↓
Used by: accelerometer_analysis.py (HARSH_BRAKE_THRESHOLD)
Used by: audio_analysis.py (NOISE_SPIKE_THRESHOLD)
Used by: event_fusion.py (COINCIDENCE_WINDOW_SECONDS)
Used by: velocity_model.py (VELOCITY_WINDOW_HOURS)
Used by: every other module

helpers.py (utility functions)
    ↓
Used by: data_ingestion/ (calculate_time_statistics)
Used by: signal_processing/ (smooth_time_series)
Used by: earnings_forecast/ (create_time_bins)
Used by: processing/ (detect_outliers_iqr)
Used by: dashboard/ (setup_plotting_style)

logger.py (debugging)
    ↓
Used by: every module (to log progress)
Used by: main.py (orchestration logging)
```
