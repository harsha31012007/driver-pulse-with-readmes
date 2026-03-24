# 📚 DRIVER PULSE - COMPLETE CODE EXPLANATIONS

---

## 📄 FILE 1: `main.py` — The Orchestrator Pipeline

### **📌 FILE OVERVIEW**

**What this file does:**
- Acts as the entry point and main conductor for the entire Driver Pulse system
- Orchestrates all processing steps in correct order
- Can generate sample data for testing
- Coordinates data ingestion → processing → analysis → output generation

**Role in project:**
- Central hub that connects all modules
- Called by users to run the complete analysis pipeline
- Manages data flow between components

---

### **🔍 LINE-BY-LINE EXPLANATION**

```python
import os                                    # Line 1: Access file system operations
import sys                                   # Line 2: System operations (path management)
import pandas as pd                          # Line 3: Data manipulation library
import numpy as np                           # Line 4: Numerical computing
from datetime import datetime, timedelta     # Line 5: Date/time handling
import argparse                              # Line 6: Command-line argument parsing

# Add project root to path
sys.path.append(os.path.dirname(os.path.abspath(__file__)))
# Line 8-10: This allows imports from other project folders
# os.path.abspath(__file__) = gets full path of THIS file
# os.path.dirname() = gets folder containing this file
# sys.path.append() = tells Python where to look for imports
```

**Why these imports?**
- `pandas` & `numpy`: Handle data in table format
- `datetime`: Track event timestamps
- `argparse`: Let users pass options like `--generate-sample-data`

```python
from data_ingestion.load_data import DataLoader  # Line 12
# Imports class that loads CSV files
# "from folder.file import ClassName"

from data_ingestion.clean_data import DataCleaner  # Line 13
# Imports class that cleans/normalizes data

from signal_processing.accelerometer_analysis import AccelerometerAnalyzer  # Line 14
# Imports class for analyzing motion sensor data

from signal_processing.audio_analysis import AudioAnalyzer  # Line 15
# Imports class for analyzing audio/noise data

from signal_processing.event_fusion import EventFusion  # Line 16
# Imports class that combines accelerometer + audio insights

from earnings_forecast.velocity_model import EarningsVelocityModel  # Line 17
# Imports class for calculating earnings per hour

from earnings_forecast.goal_prediction import GoalPredictor  # Line 18
# Imports class for predicting if driver hits daily goal

from processing.event_logger import EventLogger  # Line 19
# Imports class for creating readable event logs (CSV files)

from processing.trip_summary import TripSummary # Line 20
# Imports class for creating trip-by-trip summaries

from utils.config import config               # Line 21
# Imports all configuration constants (thresholds, settings)

from utils.helpers import load_sample_data_config  # Line 22
# Imports helper function for generating sample data
```

---

### **⚙️ DriverPulsePipeline CLASS**

```python
class DriverPulsePipeline:
    """Main pipeline orchestrator for Driver Pulse system."""
    
    def __init__(self, data_dir: str = "./data", output_dir: str = "./outputs"):
        # Lines 25-26: Constructor - runs when object is created
        # Parameters:
        #   data_dir: where input CSV files are located
        #   output_dir: where results will be saved
        
        self.data_dir = data_dir                    # Line 27: Store data location
        self.output_dir = output_dir                # Line 28: Store output location
        
        # Lines 31-40: Initialize all components
        # Think of these as "tools in a toolbox"
        self.data_loader = DataLoader(data_dir)                 # Tool to load data
        self.data_cleaner = DataCleaner()                       # Tool to clean data
        self.accel_analyzer = AccelerometerAnalyzer()           # Tool to analyze motion
        self.audio_analyzer = AudioAnalyzer()                   # Tool to analyze sound
        self.event_fusion = EventFusion()                       # Tool to combine events
        self.velocity_model = EarningsVelocityModel()           # Tool to calc $/hour
        self.goal_predictor = GoalPredictor()                   # Tool to predict goals
        self.event_logger = EventLogger(output_dir)             # Tool to log events
        self.trip_summarizer = TripSummarizer()                 # Tool for trip reports
        
        # Lines 43-44: Ensure output folder exists
        os.makedirs(output_dir, exist_ok=True)
        # exist_ok=True means "don't error if folder already exists"
```

---

### **🔄 run_pipeline() METHOD**

```python
def run_pipeline(self, generate_sample_data: bool = False):
    """Run the complete Driver Pulse pipeline."""
    
    # Line 46-47: Print welcome message
    print("🚗 Starting Driver Pulse Pipeline...")
    print("=" * 50)
    
    # STEP 1: Generate sample data if requested
    # Lines 49-52:
    if generate_sample_data:  # If user passed --generate-sample-data flag
        print("📊 Generating sample data...")
        self._generate_sample_data()  # Call method to create fake test data
        print("✅ Sample data generated successfully")
    
    # STEP 2: Load and clean data
    # Lines 54-59:
    print("\n📂 Loading and cleaning data...")
    
    raw_data = self.data_loader.load_all_data()
    # Loads 6 CSV files into dictionary:
    # {'trips': DataFrame, 'drivers': DataFrame, 'accelerometer': DataFrame, ...}
    
    self.data_loader.validate_data_structure(raw_data)
    # Checks: Do all files have required columns? Are they in right format?
    
    cleaned_data = self.data_cleaner.clean_all_data(raw_data)
    # Fixes: Bad values, wrong data types, missing data
    
    normalized_data = self.data_cleaner.normalize_signals(cleaned_data)
    # Final step: Scale/standardize data so it's ready for analysis
    
    print("✅ Data loaded and cleaned successfully")
    
    # STEP 3: Signal processing
    # Lines 61-72:
    print("\n🔍 Processing signals...")
    
    # Accelerometer analysis
    accel_df, accel_events = self.accel_analyzer.analyze_accelerometer_data(
        normalized_data['accelerometer']
    )
    # Input: 50,000 motion sensor readings
    # Output: 
    #   accel_df = dataframe with computed features
    #   accel_events = list of detected events (harsh braking, etc.)
    
    # Audio analysis
    audio_df, audio_events = self.audio_analyzer.analyze_audio_data(
        normalized_data['audio']
    )
    # Input: 10,000 audio samples with dB levels
    # Output:
    #   audio_df = dataframe with smoothed audio data
    #   audio_events = list of detected noise events
    
    print("✅ Signal processing completed")
    
    # STEP 4: Event fusion
    # Lines 74-78:
    print("\n🔗 Fusing multi-signal events...")
    
    fused_events = self.event_fusion.fuse_signals(accel_events, audio_events)
    # Combines:
    # - Harsh brake (accel event) + Horn honk (audio event)
    # = Stress event (both signals together)
    
    fused_df = self.event_fusion.create_event_dataframe(fused_events)
    # Converts list of events to DataFrame for easier handling
    
    print("✅ Event fusion completed")
    
    # STEP 5: Earnings analysis
    # Lines 80-100:
    print("\n💰 Analyzing earnings and goals...")
    
    velocity_data = self.velocity_model.calculate_earnings_velocity(
        normalized_data['earnings_log'],
        normalized_data['trips']
    )
    # Calculates: $X per hour for each driver
    
    self.velocity_model.build_velocity_models(velocity_data)
    # Creates statistical models for each driver's earnings pattern
    
    forecasts = self.velocity_model.forecast_earnings(velocity_data)
    # Predicts: What will driver earn in next 8 hours?
    
    velocity_metrics = self.velocity_model.calculate_velocity_metrics(velocity_data)
    # Calculates summary metrics (average velocity, stability, etc.)
    
    goal_predictions = self.goal_predictor.predict_goal_achievement(
        normalized_data['goals'],
        velocity_metrics,
        forecasts
    )
    # Predicts: Will driver hit their $200 daily goal? 80% likely?
    
    print("✅ Earnings analysis completed")
    
    # STEP 6: Generate outputs
    # Lines 102-120:
    print("\n📋 Generating outputs...")
    
    flagged_logs = self.event_logger.create_flagged_moments_log(
        accel_events, audio_events, fused_events,
        accel_df, audio_df
    )
    # Creates CSV file: "flagged_moments.csv"
    # Lists every detected stress event with timestamp, type, confidence
    
    trip_summaries = self.trip_summarizer.create_trip_summaries(
        normalized_data['trips'],
        fused_events,
        accel_events,
        audio_events
    )
    # Creates summary for each trip:
    # - Duration, fare, stress score, safety rating, recommendations
    
    self.trip_summarizer.save_trip_summaries(trip_summaries)
    # Saves to CSV file: "trip_summaries.csv"
    
    print("✅ Outputs generated successfully")
    
    # STEP 7: Generate summary report
    # Lines 122-127:
    print("\n📊 Generating summary report...")
    
    self._generate_summary_report(
        flagged_logs, trip_summaries, goal_predictions, velocity_metrics
    )
    # Creates file: "pipeline_summary.txt"
    # Statistics like: "Total events: 18", "Avg safety score: 6.8/10"
    
    print("\n🎉 Driver Pulse Pipeline completed successfully!")
    print(f"📁 Outputs saved to: {self.output_dir}")
    
    # Return results as dictionary for programmatic access
    return {
        'flagged_events': flagged_logs,
        'trip_summaries': trip_summaries,
        'goal_predictions': goal_predictions,
        'velocity_metrics': velocity_metrics
    }
```

---

### **🧠 SIMPLE SUMMARY**

**What this file does in simple words:**
1. Opens CSV files (data loading)
2. Fixes bad data (data cleaning)
3. Analyzes motion sensor → finds harsh braking, acceleration
4. Analyzes audio sensor → finds loud noises
5. Combines insights: harsh brake + horn at same time = stress event
6. Calculates how much $/hour driver is earning
7. Predicts if driver will hit daily goal
8. Saves everything to output files

**Like a cooking recipe:**
- Get ingredients (CSV files)
- Prep ingredients (clean data)
- Cook accelerometer (signal processing)
- Cook audio (signal processing)
- Mix both together (event fusion)
- Add earnings sauce (earnings analysis)
- Plate nicely (save outputs)
- Serve to customer (dashboard)

---

## 📄 FILE 2: `load_data.py` — Data Loader

### **📌 FILE OVERVIEW**

**What this file does:**
- Reads CSV files from disk into memory
- Validates that files exist and have correct structure
- Checks that required columns are present
- Reports loading progress and errors

**Role in project:**
- First step of data pipeline
- Ensures data quality before processing
- Fails fast if data is missing/corrupt

---

### **🔍 LINE-BY-LINE EXPLANATION**

```python
class DataLoader:
    """Handles loading of all driver pulse data sources."""
    
    def __init__(self, data_dir: str = "./data"):
        # Line 12-13: Constructor sets the data folder path
        self.data_dir = data_dir
        # Stores: "./data" (or custom path if user provides one)
        
        # Lines 14-20: Define which files we need to find
        self.required_files = {
            'trips': 'trips/trips.csv',                              # Trip data
            'drivers': 'drivers/drivers.csv',                        # Driver info
            'accelerometer': 'sensor_data/accelerometer_data.csv',  # Motion sensor
            'audio': 'sensor_data/audio_intensity_data.csv',        # Audio sensor
            'goals': 'earnings/driver_goals.csv',                   # Daily goals
            'earnings_log': 'earnings/earnings_velocity_log.csv'    # Earnings history
        }
        # Dictionary format: 'name': 'path/to/file.csv'
        # Access example: self.required_files['trips'] = 'trips/trips.csv'

    def load_all_data(self) -> Dict[str, pd.DataFrame]:
        """Load all required data files and return as dictionary."""
        # Line 22-30: Main loading method
        
        data = {}  # Empty dictionary to store loaded data
        
        # Loop through each required file
        for key, relative_path in self.required_files.items():
            # Example iteration 1: key='trips', relative_path='trips/trips.csv'
            
            full_path = os.path.join(self.data_dir, relative_path)
            # Line 26: Combine folder + relative path = full path
            # Example: "./data" + "trips/trips.csv" = "./data/trips/trips.csv"
            
            if not os.path.exists(full_path):  # Line 28: Check if file exists
                raise FileNotFoundError(f"Required data file not found: {full_path}")
                # Immediately stop with error (fail fast pattern)
            
            try:  # Line 30: Try to load CSV
                df = pd.read_csv(full_path)
                # pd.read_csv = read CSV file into DataFrame
                # DataFrame = table with rows and columns
                
                data[key] = df
                # Store dataframe in dictionary under key name
                # Example: data['trips'] = <DataFrame with 150 rows>
                
                print(f"✓ Loaded {key}: {len(df)} rows from {full_path}")
                # Line 33: User feedback (✓ = success checkmark)
            
            except Exception as e:  # Line 34: If reading fails
                raise ValueError(f"Error loading {key} from {full_path}: {str(e)}")
                # Stop pipeline with descriptive error message
        
        return data
        # Line 36: Return dictionary with all loaded DataFrames
        # Example return: {
        #   'trips': <150 rows>,
        #   'drivers': <10 rows>,
        #   'accelerometer': <50000 rows>,
        #   'audio': <10000 rows>,
        #   'goals': <10 rows>,
        #   'earnings_log': <500 rows>
        # }

    def validate_data_structure(self, data: Dict[str, pd.DataFrame]) -> bool:
        """Validate that all dataframes have required columns."""
        # Line 38-52: Validation method
        
        # Define what columns MUST exist in each file
        required_columns = {
            'trips': ['trip_id', 'driver_id', 'start_time', 'end_time', 'fare'],
            # Trips must have: ID, driver, start, end, money
            
            'drivers': ['driver_id', 'rating', 'city'],
            # Driver info must have: ID, rating, city
            
            'accelerometer': ['timestamp', 'ax', 'ay', 'az'],
            # Motion sensor must have: time, X acceleration, Y, Z
            
            'audio': ['timestamp', 'decibel_level'],
            # Audio must have: time, loudness
            
            'goals': ['driver_id', 'daily_goal'],
            # Goals must have: driver ID, daily earnings goal
            
            'earnings_log': ['timestamp', 'driver_id', 'earnings']
            # Earnings must have: time, driver, amount earned
        }
        
        # Loop through each loaded dataframe
        for key, df in data.items():  # Example: key='trips', df=<DataFrame>
            
            if key in required_columns:  # Line 47: Is this a known file?
                
                # Find missing columns
                missing_cols = set(required_columns[key]) - set(df.columns)
                # set(x) - set(y) = items in x but NOT in y
                # Example: {'start_time', 'end_time'} - {'trip_id', 'driver_id', 'start_time', 'end_time', 'fare'} = {}
                # (empty = all columns present ✓)
                
                if missing_cols:  # Line 48: Are columns missing?
                    raise ValueError(f"Missing required columns in {key}: {missing_cols}")
                    # Stop with error, tell user what's wrong
        
        return True
        # Line 51: If all checks pass, return True

    def get_data_summary(self, data: Dict[str, pd.DataFrame]) -> Dict[str, Dict]:
        """Generate summary statistics for all loaded data."""
        # Line 52-61: Creates info about loaded data
        
        summary = {}  # Empty dict for summary
        
        for key, df in data.items():  # Loop through each loaded file
            # Example: key='trips', df=<DataFrame with 150 rows, 5 columns>
            
            summary[key] = {
                'rows': len(df),                    # How many rows?
                'columns': len(df.columns),         # How many columns?
                'memory_usage_mb': df.memory_usage(deep=True).sum() / 1024 / 1024,
                # How much memory does this table use? (converted to MB)
                
                'null_counts': df.isnull().sum().to_dict(),
                # For each column, count missing values (NaN, None, etc.)
                # Example: {'trip_id': 0, 'driver_id': 2, 'fare': 0}
                # (2 missing driver IDs)
                
                'dtypes': df.dtypes.to_dict()
                # For each column, what data type? (string, number, date, etc.)
                # Example: {'trip_id': 'object', 'fare': 'float64'}
            }
        
        return summary
        # Returns dictionary like:
        # {
        #   'trips': {'rows': 150, 'columns': 5, 'memory_usage_mb': 0.05, ...},
        #   'drivers': {'rows': 10, 'columns': 3, ...},
        #   ...
        # }
```

---

### **⚙️ FLOW WITHIN FILE**

1. **User creates DataLoader object** → `__init__()` runs
2. **User calls `load_all_data()`** → Reads all 6 CSV files into memory
3. **User calls `validate_data_structure()`** → Checks all required columns exist
4. **User calls `get_data_summary()`** → Gets info about data (rows, columns, memory)
5. Returns results back to main pipeline

---

### **🧠 SIMPLE SUMMARY**

**What this file does in simple words:**
- Opens 6 CSV files from ./data folder
- Checks that files exist
- Checks that they have the right columns
- Reports how many rows and columns each file has
- Gives data to the rest of the pipeline

**Like a librarian:**
- Check each book exists on shelf
- Verify each book has all expected chapters
- Count pages in each book
- Hand books to students

---

## 📄 FILE 3: `clean_data.py` — Data Cleaner

### **📌 FILE OVERVIEW**

**What this file does:**
- Fixes broken/bad data (negative fares, wrong dates, negative acceleration)
- Normalizes timestamps to correct format
- Removes duplicate rows
- Fills missing values
- Removes extreme outliers

**Role in project:**
- Second step after data loading
- Ensures all downstream processing works on clean data
- Prevents errors in analysis

---

### **🔍 KEY METHODS EXPLANATION**

```python
class DataCleaner:
    """Handles cleaning and preprocessing of all driver pulse data."""
    
    def __init__(self):
        # Define acceptable timestamp formats
        self.timestamp_formats = [
            '%Y-%m-%d %H:%M:%S',        # 2024-01-15 10:05:30
            '%Y-%m-%d %H:%M:%S.%f',     # 2024-01-15 10:05:30.123456
            '%Y-%m-%dT%H:%M:%S',        # 2024-01-15T10:05:30
            '%Y-%m-%dT%H:%M:%S.%f'      # 2024-01-15T10:05:30.123456
        ]
        # Why multiple formats? Different systems save dates differently

    def _clean_trips_data(self, df: pd.DataFrame) -> pd.DataFrame:
        """Clean trips data - remove bad rows."""
        df = df.copy()  # Work on copy, don't modify original
        
        # Step 1: Fix date formats
        df = self._normalize_timestamps(df, 'start_time')  # Parse start_time
        df = self._normalize_timestamps(df, 'end_time')    # Parse end_time
        
        # Step 2: Remove rows with missing required columns
        df = df.dropna(subset=['trip_id', 'driver_id', 'fare'])
        # Drop rows where trip_id, driver_id, or fare is missing
        
        # Step 3: Remove negative fares (impossible in real world)
        df = df[df['fare'] >= 0]  # Keep only positive fares
        
        # Step 4: Calculate and validate trip duration
        df['duration_minutes'] = (df['end_time'] - df['start_time']).dt.total_seconds() / 60
        # Subtract end time from start time to get duration
        # .dt.total_seconds() = convert to seconds
        # / 60 = convert to minutes
        
        df = df[df['duration_minutes'] > 0]  # Remove trips that last 0 minutes
        
        # Step 5: Remove duplicate trips
        df = df.drop_duplicates(subset=['trip_id'])
        # If same trip_id appears twice, keep only first one
        
        print(f"✓ Cleaned trips: {len(df)} valid trips remaining")
        return df

    def _clean_accelerometer_data(self, df: pd.DataFrame) -> pd.DataFrame:
        """Clean motion sensor data."""
        df = df.copy()
        
        # Step 1: Normalize timestamps
        df = self._normalize_timestamps(df, 'timestamp')
        
        # Step 2: Convert acceleration columns to numbers
        accel_cols = ['ax', 'ay', 'az']
        for col in accel_cols:
            if col in df.columns:
                df[col] = pd.to_numeric(df[col], errors='coerce')
                # 'coerce' = if can't convert, make it NaN
        
        # Step 3: Remove rows with missing acceleration data
        df = df.dropna(subset=accel_cols)
        # Drop rows where ax, ay, or az is NaN
        
        # Step 4: Remove extreme outliers
        # Normal car acceleration: -10 to +10 m/s² (about -1 to +1 g)
        # But we use unrealistic 50 m/s² as limit to catch sensor malfunctions
        accel_magnitude = np.sqrt(df['ax']**2 + df['ay']**2 + df['az']**2)
        # Calculate total acceleration magnitude
        # magnitude = sqrt(ax² + ay² + az²)
        
        df = df[accel_magnitude <= 50]  # Remove if > 50 m/s²
        # This catches broken sensors (which report 999 or -999 values)
        
        print(f"✓ Cleaned accelerometer: {len(df)} valid readings remaining")
        return df

    def _clean_audio_data(self, df: pd.DataFrame) -> pd.DataFrame:
        """Clean audio data - remove impossible dB values."""
        df = df.copy()
        
        # Step 1: Normalize timestamps
        df = self._normalize_timestamps(df, 'timestamp')
        
        # Step 2: Convert dB levels to numbers
        if 'decibel_level' in df.columns:
            df['decibel_level'] = pd.to_numeric(df['decibel_level'], errors='coerce')
        
        # Step 3: Remove missing values
        df = df.dropna(subset=['decibel_level'])
        
        # Step 4: Remove impossible dB values
        # Normal range: 0 dB (silence) to 140 dB (jet engine)
        # Anything outside = sensor error
        df = df[(df['decibel_level'] >= 0) & (df['decibel_level'] <= 140)]
        
        print(f"✓ Cleaned audio: {len(df)} valid readings remaining")
        return df
```

---

### **🧠 SIMPLE SUMMARY**

**What this file does in simple words:**
- Removes trash data (negative wages, impossible dates, broken sensor readings)
- Fixes date formats that are inconsistent
- Standardizes data so analysis works
- Removes exact duplicates
- Removes extreme outliers that indicate broken sensors

**Like a janitor:**
- Sweep out the garbage
- Organize messily filed papers
- Fix typos
- Throw away broken items

---

## 📄 FILE 4: `accelerometer_analysis.py` — Motion Sensor Analyzer

### **📌 FILE OVERVIEW**

**What this file does:**
- Takes raw 3-axis acceleration data (ax, ay, az)
- Extracts 15+ features (jerk, variance, frequency domain)
- Applies 3-stage smoothing filters
- Detects peaks (sudden events)
- Classifies events as harsh braking, harsh acceleration, cornering, bumps

**Role in project:**
- Analyzes motion sensor data independently
- Produces list of acceleration-based events
- These events feed into event fusion

---

### **⚙️ KEY FUNCTIONS EXPLAINED**

```python
def compute_advanced_features(self, df: pd.DataFrame) -> pd.DataFrame:
    """Extract 15+ meaningful features from raw acceleration."""
    
    # FEATURE 1: Total magnitude (total force felt)
    df['magnitude'] = np.sqrt(df['ax']**2 + df['ay']**2 + df['az']**2)
    # Example: ax=1.0, ay=0.5, az=9.9 (gravity)
    # magnitude = sqrt(1² + 0.5² + 9.9²) = 10.1 g-force
    
    # FEATURE 2: Horizontal magnitude (sideways + forward/backward)
    df['horizontal_magnitude'] = np.sqrt(df['ax']**2 + df['ay']**2)
    # Ignores gravity (az). What driver feels horizontally
    # Example: sqrt(1² + 0.5²) = 1.12 g
    
    # FEATURE 3: Lateral acceleration (side-to-side, turning)
    df['lateral_g'] = np.abs(df['ay'])  # Absolute value of ay
    # If ay = -1.5, then lateral_g = 1.5
    # Useful for detecting sharp turns
    
    # FEATURE 4: Vertical bumps
    df['vertical_g'] = np.abs(df['az'] - 9.8)  # Remove gravity baseline
    # Earth's gravity = 9.8 m/s² always
    # Anything more = a bump
    # Example: az=10.2, so bump = |10.2 - 9.8| = 0.4 g
    
    # FEATURE 5-7: Jerk (rate of change of acceleration)
    # Why jerk? Smooth braking has low jerk. Emergency brake has HIGH jerk
    df['jerk_x'] = np.gradient(df['ax'])   # Rate of change in ax
    df['jerk_y'] = np.gradient(df['ay'])   # Rate of change in ay
    df['jerk_z'] = np.gradient(df['az'])   # Rate of change in az
    df['jerk_magnitude'] = np.sqrt(df['jerk_x']**2 + df['jerk_y']**2 + df['jerk_z']**2)
    
    # np.gradient = difference between consecutive values
    # [1, 2, 4, 7] → gradient = [1, 1.5, 2.5, 3] (differences)
    
    # FEATURES 8-16: Statistical features in rolling windows
    for window in [3, 5, 10]:
        # window = look at last 3, 5, or 10 samples at a time
        # Example with window=5: look at last 0.5 seconds (5 samples × 0.1 sec)
        
        df[f'magnitude_std_{window}'] = df['magnitude'].rolling(window, min_periods=1).std()
        # Standard deviation = how much variation?
        # Low std = smooth driving. High std = jerky driving
        
        df[f'magnitude_var_{window}'] = df['magnitude'].rolling(window, min_periods=1).var()
        # Variance = similar to std (statistical spread)
        
        df[f'jerk_max_{window}'] = df['jerk_magnitude'].rolling(window, min_periods=1).max()
        # Maximum jerk in window = peak acceleration change
    
    # FEATURES 17-18 (if enough data): Frequency domain
    if len(df) > 20:  # Need at least 20+ samples for FFT
        fft_vals = np.fft.fft(df['magnitude'].values)
        # FFT = Fast Fourier Transform
        # Converts time-domain data (over time) to frequency-domain
        # Shows: what vibration frequencies are present?
        
        fft_freq = np.fft.fftfreq(len(df), 1/self.SAMPLING_RATE)
        # Get frequency values for FFT results
        
        # Find dominant frequency (most common vibration)
        dominant_freq_idx = np.argmax(np.abs(fft_vals[1:len(fft_vals)//2])) + 1
        df['dominant_frequency'] = fft_freq[dominant_freq_idx]
        # Useful for bump detection (bumps vibrate at certain frequencies)
        
        df['frequency_power'] = np.abs(fft_vals[dominant_freq_idx])
        # Strength of that dominant frequency
    
    return df  # DataFrame now has 15+ features!
```

**Why all these features?**
- Each feature captures different aspect of motion
- Machine learning models use multiple features for better classification
- Some events visible in one feature but not another

---

### **🔍 advanced_smoothing() METHOD**

```python
def advanced_smoothing(self, df: pd.DataFrame, column: str = 'horizontal_magnitude') -> pd.DataFrame:
    """Apply 3-stage filtering to remove sensor noise while keeping real events."""
    
    # Why 3 stages? Each filter has different purpose
    # Too much filtering = lose real events (false negatives)
    # Too little filtering = noise looks like events (false positives)
    
    # STAGE 1: Median filter (removes spikes)
    df[f'{column}_median'] = df[column].rolling(window=3, center=True, min_periods=1).median()
    # window=3 = look at 3 consecutive samples
    # center=True = use current + 1 before + 1 after (not just previous samples)
    # median() = middle value of 3 samples
    # Example: [1, 100, 2] → median = 2 (removes the spike 100)
    
    # STAGE 2: Savitzky-Golay filter (smooths while keeping sharp edges)
    if len(df) > 7:
        window_length = min(11, len(df) if len(df) % 2 == 1 else len(df) - 1)
        # window_length must be odd number
        
        df[f'{column}_smooth'] = signal.savgol_filter(
            df[f'{column}_median'],  # Input: already median-filtered
            window_length=window_length,
            polyorder=3  # Polynomial order = how curvy fit function is
        )
        # Savitzky-Golay = fits polynomial to each window of data
        # Result: smooth curve that doesn't round off peaks
    else:
        df[f'{column}_smooth'] = df[f'{column}_median']
    
    # STAGE 3: Exponential Weighted Moving Average (recent samples weighted more)
    df[f'{column}_final'] = df[f'{column}_smooth'].ewm(alpha=0.3, adjust=False).mean()
    # ewm() = exponential weighted moving average
    # alpha=0.3 = how much weight for recent samples (0-1)
    # alpha=0.3 = 30% weight for current + recursive for older samples
    # Result: recent data affects output more than old data
    
    return df
```

**3-Stage Filter Analogy:**
1. **Median filter** = Use eraser to remove pencil spikes from paper
2. **Savitzky-Golay** = Trace over with marker (smooths but keeps sharp lines)
3. **EMA** = Blur recent parts more than old parts (adaptive smoothing)

---

### **🧠 SIMPLE SUMMARY**

**What this file does in simple words:**
1. Takes raw motion sensor readings (ax, ay, az)
2. Calculates 15+ useful numbers from them (jerk, variance, frequency)
3. Cleans up noise with 3-layer filtering
4. Finds sudden peaks in the data
5. Classifies each peak as: harsh braking OR harsh acceleration OR cornering OR bump
6. Returns list of detected events with confidence scores

**Like a fitness tracker:**
- Raw accelerometer data = steps and movements
- Features = distance walked, stairs climbed, intensity level
- Filtering = smooths out measurement errors
- Classification = identifies exercise type (running vs walking)

---

## 📄 FILE 5: `event_fusion.py` — Multi-Signal Combiner

### **📌 FILE OVERVIEW**

**What this file does:**
- Takes accelerometer events + audio events separately
- Finds events that happen at the same time (within 5 seconds)
- Applies combination rules (e.g., harsh brake + horn = stress)
- Calculates combined confidence score
- Merges overlapping events

**Role in project:**
- Combines insights from two sensors
- Creates "stress events" that indicate true driver stress
- More intelligent than single signals alone

---

### **⚙️ KEY METHOD EXPLAINED**

```python
def fuse_signals(self, accel_events: List[Dict], audio_events: List[Dict]) -> List[Dict]:
    """Main method: combine accelerometer and audio events."""
    
    # STEP 1: Find coincident events (events at same time)
    coincident_events = self.find_coincident_events(accel_events, audio_events)
    # Harsh brake + horn at same time = related!
    
    # STEP 2: Add significant single-signal events
    single_events = self.add_single_signal_events(accel_events, audio_events)
    # Very high confidence accel events (without audio) still matter
    
    # STEP 3: Combine all events
    all_events = coincident_events + single_events
    # Merge the two lists
    
    # STEP 4: Sort by time
    all_events.sort(key=lambda x: x['timestamp'])
    # Put in chronological order
    
    # STEP 5: Merge overlapping events
    merged = self.merge_overlapping_events(all_events)
    # If event A (10 AM-10:05) and event B (10:03-10:08) overlap
    # Merge into one event (10 AM-10:08)
    
    return merged
```

**Stress combination rules:**
```python
'harsh_braking + noise_spike': 'high_stress'
# Harsh brake + sudden loud noise = HIGH stress situation
# Example: traffic incident, sudden stop

'harsh_acceleration + noise_spike': 'high_stress'
# Harsh acceleration + loud noise = HIGH stress
# Example: road rage, aggressive driving

'extreme_noise + harsh_braking': 'critical_stress'
# Very loud noise + harsh brake = CRITICAL
# Example: siren + emergency stop (ambulance scenario)
```

**Confidence Calculation:**
```python
accel_confidence = 0.9 * 0.6 = 0.54  # 60% weight on accelerometer
audio_confidence = 0.8 * 0.4 = 0.32  # 40% weight on audio
combined = 0.54 + 0.32 = 0.86        # 86% confident this is a stress event

# Why 60-40 split?
# Accelerometer more reliable (less false positives)
# Audio can be triggered by radio, passengers, etc.
```

---

### **😌 SIMPLE SUMMARY**

**What this file does in simple words:**
- Watches for events from BOTH sensors at same time
- If harsh brake and horn honk together = definitely stressful
- If just harsh brake alone = maybe stressful (medium confidence)
- Combines the signals into one "stress event"
- Merges overlapping events to avoid duplicates

---

## 📄 FILE 6: `velocity_model.py` — Earnings Per Hour Calculator

### **📌 FILE OVERVIEW**

**What this file does:**
- Takes earnings history (timestamp + amount)
- Calculates earnings per hour using rolling window
- Smooths velocity to remove random fluctuations
- Builds predictive models for each driver
- Forecasts future earnings

**Role in project:**
- Calculates key metric: $/hour
- Enables goal prediction
- Shows driver their earning pace in real-time

---

### **⚙️ KEY METHOD EXPLAINED**

```python
def calculate_earnings_velocity(self, earnings_log: pd.DataFrame, trips: pd.DataFrame) -> pd.DataFrame:
    """Calculate earnings velocity ($/hour) for drivers."""
    
    # STEP 1: Merge data
    merged_data = self._merge_earnings_with_trips(earnings_log, trips)
    
    velocity_data = []
    
    # STEP 2: For each driver
    for driver_id in merged_data['driver_id'].unique():
        driver_data = merged_data[merged_data['driver_id'] == driver_id].copy()
        # Get only this driver's earnings
        
        driver_data = driver_data.sort_values('timestamp')
        # Sort by time (oldest first)
        
        # STEP 3: Calculate cumulative earnings
        driver_data['cumulative_earnings'] = driver_data['earnings'].cumsum()
        # cumsum() = running total
        # [100, 50, 75] → [100, 150, 225]
        
        # STEP 4: Calculate hours elapsed from start
        driver_data['hours_elapsed'] = (
            driver_data['timestamp'] - driver_data['timestamp'].min()
        ).dt.total_seconds() / 3600  # Convert seconds to hours
        # Example: First entry = 0 hours, 10th entry = 2.5 hours
        
        # STEP 5: Calculate rolling velocity (4-hour window)
        driver_data = self._calculate_rolling_velocity(driver_data)
        
        velocity_data.append(driver_data)
    
    return pd.concat(velocity_data, ignore_index=True)
    # Combine all drivers' velocity data into one table
```

**Velocity Calculation Detailed:**
```python
def _calculate_rolling_velocity(self, driver_data: pd.DataFrame) -> pd.DataFrame:
    """Calculate $/hour using rolling 4-hour window."""
    
    # 4-hour window means: look at last 4 hours
    window_size = int(self.VELOCITY_WINDOW_HOURS * 4)
    # VELOCITY_WINDOW_HOURS = 4, so window_size = 16 (15-min time bins)
    
    # Sum earnings in last 4 hours
    driver_data['rolling_earnings'] = driver_data['earnings'].rolling(
        window=window_size, min_periods=1
    ).sum()
    # Example: [100, 50, 75, 60, 90] with window=2
    # → [100, 150, 125, 135, 150]
    
    # Calculate hours in window
    driver_data['rolling_hours'] = driver_data['hours_elapsed'].rolling(
        window=window_size, min_periods=1
    ).apply(lambda x: x.max() - x.min() if len(x) > 1 else 0)
    # Get time span (max - min)
    
    # Calculate velocity
    driver_data['earnings_per_hour'] = np.where(
        driver_data['rolling_hours'] > 0,
        driver_data['rolling_earnings'] / driver_data['rolling_hours'],
        0  # If no hours, set to 0
    )
    # earnings_per_hour = total$ / hours elapsed
    # Example: $200 earned / 4 hours = $50/hour
    
    # Smooth to final answer
    driver_data['earnings_per_hour_smooth'] = driver_data['earnings_per_hour'].rolling(
        window=3, min_periods=1, center=True
    ).mean()
    # Average with neighbors to remove jitter
    
    return driver_data
```

---

### **🧠 SIMPLE SUMMARY**

**What this file does in simple words:**
1. Tracks earnings over time
2. Every 15 minutes, calculates: "How much $ earned in last 4 hours?"
3. Divides that by hours to get $/hour
4. Smooths the number (removes random jumps)
5. Shows driver their current earning pace

**Like a speedometer:**
- Distance gone = earnings so far ($100)
- Time elapsed = hours worked (2 hours)
- Speed = distance/time = $100 / 2 hours = $50/hour
- But speedometer bounces (raw $/hour), so smooth it (filtered $/hour)

---

---

# 🎉 END OF CODE EXPLANATIONS

**Key Takeaways:**
- `main.py` orchestrates all steps
- `load_data.py` reads CSVs
- `clean_data.py` fixes bad data
- `accelerometer_analysis.py` analyzes motion
- `event_fusion.py` combines signals
- `velocity_model.py` calculates $/hour
- All files work together in a pipeline fashion
