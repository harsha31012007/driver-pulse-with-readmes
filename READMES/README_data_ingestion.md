# 📁 data_ingestion/ — Data Loading & Validation Module

## **📌 Folder Purpose**

This folder is responsible for:
- **Loading raw data** from CSV files into memory
- **Validating data structure** (checking required columns exist)
- **Cleaning & normalizing data** (fixing bad values, standardizing formats)
- **Error reporting** (telling user what's wrong if data is invalid)

**Your data is dirty. This folder makes it clean.**

---

## **📂 Files in This Folder**

### **1. `load_data.py`**
- **Purpose:** Reads CSV files from disk
- **Responsibility:** Ensures all 6 required files exist and loads them into DataFrames
- **Key class:** `DataLoader`
- **Main methods:**
  - `load_all_data()` → Loads 6 CSVs
  - `validate_data_structure()` → Checks required columns present
  - `get_data_summary()` → Reports data statistics (rows, memory, null counts)

### **2. `clean_data.py`**
- **Purpose:** Fixes broken/invalid data
- **Responsibility:** Removes corrupted rows, normalizes dates, removes outliers
- **Key class:** `DataCleaner`
- **Main methods:**
  - `clean_all_data()` → Cleans all 6 datasets
  - `_clean_trips_data()` → Removes negative fares, negative durations
  - `_clean_accelerometer_data()` → Removes extreme acceleration values
  - `_clean_audio_data()` → Removes impossible dB values
  - `_normalize_timestamps()` → Converts date strings to datetime objects

### **3. `__init__.py`**
- **Purpose:** Makes this folder a Python package
- **Responsibility:** Allows other modules to import from this folder
- **Content:** Usually empty or imports key classes

---

## **⚙️ Overall Functionality**

### **What does this folder do?**

**Input:** Raw CSV files on disk (messy, may have errors)
```
./data/
  ├── trips/
  │   └── trips.csv          (150 rows, some with bad data)
  ├── drivers/
  │   └── drivers.csv        (10 rows, some missing ratings)
  ├── sensor_data/
  │   ├── accelerometer_data.csv   (50,000 rows, some broken sensors)
  │   └── audio_intensity_data.csv (10,000 rows, some negative dB values)
  ├── earnings/
  │   ├── driver_goals.csv         (10 rows)
  │   └── earnings_velocity_log.csv (500 rows)
```

**Process:** 2-step cleaning pipeline
1. Load data from disk into memory
2. Fix problems:
   - Remove rows with missing critical columns
   - Remove negative values where impossible
   - Normalize date formats
   - Remove duplicates
   - Remove extreme outliers

**Output:** Clean DataFrames ready for analysis
```
{
  'trips': DataFrame(150 rows),   # All valid, no negatives
  'drivers': DataFrame(10 rows),  # No duplicates, valid ratings
  'accelerometer': DataFrame(49,500 rows),  # Removed 500 broken readings
  'audio': DataFrame(9,995 rows),  # Removed 5 impossible values
  'goals': DataFrame(10 rows),    # Clean
  'earnings_log': DataFrame(500 rows)  # Clean
}
```

---

## **🔗 Dependencies**

### **This folder depends on:**
- **`utils/config.py`** → Gets validation thresholds (e.g., max realistic acceleration)
- **External libraries:**
  - `pandas` → DataFrame operations
  - `numpy` → Numerical operations
  - `datetime` → Date/time parsing

### **This folder is used by:**
- **`main.py`** → Calls `DataLoader` and `DataCleaner` first
- **`signal_processing/`** → Receives clean accelerometer/audio data
- **`earnings_forecast/`** → Receives clean earnings data

---

## **🔄 Flow Inside Folder**

```
User calls main.py
    ↓
main.py creates DataLoader
    ↓
DataLoader.load_all_data()
    ├─ Reads trips.csv → DataFrame
    ├─ Reads drivers.csv → DataFrame
    ├─ Reads accelerometer_data.csv → DataFrame
    ├─ Reads audio_intensity_data.csv → DataFrame
    ├─ Reads driver_goals.csv → DataFrame
    ├─ Reads earnings_velocity_log.csv → DataFrame
    └─ Returns {dict: 6 DataFrames}
    ↓
DataLoader.validate_data_structure()
    ├─ Check: trips has ['trip_id', 'driver_id', 'start_time', 'end_time', 'fare']
    ├─ Check: drivers has ['driver_id', 'rating', 'city']
    ├─ Check: accelerometer has ['timestamp', 'ax', 'ay', 'az']
    └─ Return True (or raise error if missing)
    ↓
main.py creates DataCleaner
    ↓
DataCleaner.clean_all_data()
    ├─ _clean_trips_data()
    │   ├─ Normalize start_time, end_time
    │   ├─ Remove rows with missing trip_id/driver_id/fare
    │   ├─ Remove negative fares
    │   ├─ Calculate duration
    │   ├─ Remove trips with 0 or negative duration
    │   └─ Remove duplicates
    │
    ├─ _clean_drivers_data()
    │   ├─ Remove rows with missing driver_id
    │   ├─ Convert ratings to numbers
    │   ├─ Remove ratings outside [1, 5]
    │   └─ Remove duplicates
    │
    ├─ _clean_accelerometer_data()
    │   ├─ Normalize timestamps
    │   ├─ Convert ax, ay, az to numbers
    │   ├─ Remove rows with missing acceleration
    │   ├─ Remove extreme values (>50 m/s² = broken sensor)
    │   └─ Return cleaned DataFrame
    │
    ├─ _clean_audio_data()
    │   ├─ Normalize timestamps
    │   ├─ Convert decibel_level to numbers
    │   ├─ Remove missing values
    │   ├─ Remove dB values outside [0, 140] range
    │   └─ Return cleaned DataFrame
    │
    ├─ _clean_goals_data()
    │   └─ Remove rows with missing driver_id or daily_goal
    │
    └─ _clean_earnings_log_data()
        └─ Clean earnings and timestamps
    ↓
DataCleaner.normalize_signals()
    ├─ Scale accelerometer data
    ├─ Scale audio data
    └─ Return normalized data
    ↓
Clean data goes to signal_processing modules
```

---

## **📝 Important Design Decisions**

### **1. Fail-Fast Pattern**
- If ANY required file is missing → Stop immediately
- If ANY required column is missing → Stop immediately
- **Why?** Better to fail at start than process garbage data

### **2. Multiple Timestamp Formats Support**
- CSVs from different sources use different date formats
- Tried multiple formats before giving up
- **Why?** Real-world data is inconsistent

### **3. Threshold-Based Outlier Removal**
- Accelerometer: > 50 m/s² = impossible (broken sensor)
- Audio dB: outside [0, 140] = impossible
- **Why?** Physical constraints define what's possible

### **4. Work on Copies**
- All methods do `df = df.copy()` first
- Never modify original DataFrames
- **Why?** Debugging is easier; can recreate pipeline without reloading

### **5. Verbose Output**
```
✓ Loaded trips: 150 rows
✓ Cleaned trips: 149 valid trips remaining  # 1 had negative fare
✓ Loaded drivers: 10 rows
✓ Cleaned drivers: 10 valid drivers remaining  # All were good
```
- **Why?** Users can see what happened at each step

---

## **⚠️ Common Issues & Solutions**

### **Issue: "FileNotFoundError: trips.csv not found"**
**Solution:** Check `./data/trips/trips.csv` exists with exact name and path

### **Issue: "Missing required columns in trips: {'fare'}
**Solution:** Make sure CSV has column named 'fare' (not 'Price', 'Money', etc.)

### **Issue: "Cleaned trips: 0 valid trips remaining"**
**Solution:** All trips probably have negative duration or bad dates. Check data!

### **Issue: Timestamp parsing failed**
**Solution:** Date format not in recognized list. Add new format to `timestamp_formats`

---

## **🔧 How to Extend This Folder**

### **Add support for a new data file:**
1. Add entry to `required_files` dict in `DataLoader.__init__`
2. Add cleaning method `_clean_newfile_data()` in `DataCleaner`
3. Call it from `clean_all_data()`

### **Add validation for new field:**
1. Add field name to `required_columns` dict in `validate_data_structure()`
2. Add specific cleaning logic in appropriate `_clean_*()` method

### **Change cleaning thresholds:**
1. Update values in `utils/config.py` (not here)
2. Import from config instead of hardcoding

---

## **📊 Data Quality Metrics**

After running this folder, you should see:
- ✅ **Trips:** 95-100% rows retained (5-10% had errors)
- ✅ **Drivers:** 99-100% rows retained (mostly clean)
- ✅ **Accelerometer:** 90-95% rows retained (some sensor glitches)
- ✅ **Audio:** 99-100% rows retained (rarely breaks)
- ✅ **Goals:** 100% rows retained (manual input, usually clean)
- ✅ **Earnings:** 95-100% rows retained (some reconciliation issues)

---

## **📚 Key Concepts Used**

| Concept | Explanation |
|---------|-------------|
| DataFrame | Table of data (rows & columns) |
| CSV | Comma-separated values file |
| Outlier removal | Removing impossible values |
| Data validation | Checking data quality |
| Timestamp normalization | Converting different date formats to single format |
| Fail-fast | Stop immediately on errors |

---

## **✅ Success Criteria**

This folder works well if:
- ✅ All 6 CSV files load without errors
- ✅ All required columns validate successfully
- ✅ Data is 90%+ retention after cleaning
- ✅ No NaN values in critical columns
- ✅ Timestamps are consistent datetime objects
- ✅ Numbers are in realistic ranges (no -999 artifacts)
