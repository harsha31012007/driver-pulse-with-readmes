# 📁 dashboard/ — Streamlit Web Interface & Visualizations

## **📌 Folder Purpose**

This folder contains the web-based dashboard that displays analysis results:
- **Interactive visualizations** → Charts, graphs, tables
- **Real-time metrics** → Current velocity, safety rating, goal progress
- **Driver management UI** → View individual drivers, compare performance
- **Pattern analysis** → Identify trends in earnings and events

**Makes raw data understandable and presentable to drivers and managers.**

---

## **📂 Files in This Folder**

### **1. `app.py`**
- **Purpose:** Main Streamlit application entry point
- **What it does:**
  - Loads data from CSVs
  - Sets up sidebar navigation
  - Configures page theme and layout
  - Manages session state (selected driver, filters, etc.)
  - Displays company logo and title
- **Key features:** Multi-page app framework
- **Streamlit-specific:** Uses `st.set_page_config()`, sidebar setup
- **Usage:** Run with `streamlit run app.py`

### **2. `pages/1_🏠_Dashboard.py`**
- **Purpose:** Home/main dashboard showing overview
- **Displays:**
  - Total active drivers
  - Average velocity across fleet
  - Top safety issues
  - Recent flagged moments
  - Key metrics (trips today, earnings today, etc.)
- **Interactivity:** Date range selector, driver filter, metric refresh

### **3. `pages/2_📊_Performance_Analysis.py`**
- **Purpose:** Deep dive into driver performance metrics
- **Shows:**
  - Individual driver velocity trend over time
  - Safety score history
  - Event frequency (harsh braking, etc.)
  - Hourly earnings breakdown
  - Performance vs. targets
- **Charts:** Line charts (velocity trend), bar charts (events), scatter plots (time vs. earnings)

### **4. `pages/3_🏆_Leaderboard.py`**
- **Purpose:** Ranking and competition view
- **Displays:**
  - Drivers ranked by velocity (top earners)
  - Drivers ranked by safety (best drivers)
  - Drivers ranked by consistency (steadiest earnings)
  - Week-over-week improvement
  - Top/bottom performers by metric
- **Interactivity:** Sort ascending/descending, filter by threshold

### **5. `pages/4_👥_Driver_Comparison.py`**
- **Purpose:** Compare two or more drivers side-by-side
- **Features:**
  - Select 2-3 drivers for comparison
  - Show metrics side-by-side tables
  - Velocity trends overlaid on same graph
  - Event comparison (# harsh braking, etc.)
  - Safety rating comparison
- **Use case:** "Why does Driver A earn more than Driver B?"

### **6. `pages/5_🔍_Driver_Details.py`**
- **Purpose:** Deep individual driver profile
- **Shows:**
  - Driver metadata (ID, rating, tenure)
  - Daily earnings calendar
  - Last 10 trips with details
  - All events detected (time, type, severity)
  - Personalized recommendations
  - Goal progress and projected earnings
- **Drill-down:** Click on trip → See all events for that trip

### **7. `pages/6_⚡_Event_Patterns.py`**
- **Purpose:** Analyze patterns in detected events
- **Displays:**
  - Heatmap: Which hours have most harsh braking?
  - Distribution: Event types across all drivers
  - Trends: Are events increasing or decreasing over time?
  - Correlation: Events vs. earnings (do events hurt $/hour?)
  - Geographic patterns: Events by location (if available)
- **Purpose:** Identify systemic issues (e.g., "7-9 AM is dangerous")

### **8. `pages/7_💎_Earnings_Trends.py`**
- **Purpose:** Financial analysis and forecasting
- **Shows:**
  - Historical earnings by hour, day, week, month
  - Velocity rolling average (4-hour window)
  - Goal progress toward targets
  - Forecast: Projected week/month earnings
  - Factors affecting earnings (events, time of day, etc.)
  - Monthly comparison (this month vs. last month)
- **Helps:** Drivers understand earning patterns

### **9. `__init__.py`**
- Makes this a Python package

---

## **⚙️ Overall Dashboard Functionality**

### **What is Streamlit?**

Streamlit is a Python framework that turns data scripts into interactive web apps without HTML/CSS/JavaScript:

```
Traditional web app:
  You write: Python (backend) + HTML (frontend) + CSS (styling) + JavaScript (interactions)
  Time: Days/weeks to build
  
Streamlit app:
  You write: Python only
  Time: Hours to build
  Built-in: Auto-refreshing, interactive widgets, nice styling
```

### **How Dashboard Works**

**Data Flow:**
```
CSV files
  ↓
Load data with Pandas
  ↓
Process into "pages"
  ↓
User clicks on page
  ↓
Streamlit re-runs that page's Python script
  ↓
Display results to user
  ↓
User clicks button/filter
  ↓
Re-run page with new parameters
  ↓
Update display
```

**Example: Driver Details Page**

```
app.py loads flagged_moments.csv
  → 1000+ events across all drivers

Driver_Details.py runs:
  1. Let user select a driver (dropdown)
  2. Filter events: df = df[df['driver_id'] == selected_driver]
  3. Group by trip: events_per_trip = df.groupby('trip_id').size()
  4. Display:
     - Table of trips with event counts
     - Time chart of when events happened
     - Recommendations based on event types
  
User selects different driver
  → Streamlit re-runs script with new selection
  → Display updates
```

---

## **🔗 Dependencies**

### **This folder depends on:**
- **External libraries:**
  - `streamlit` → Web framework (interactive widgets, chart support)
  - `pandas` → Data manipulation
  - `numpy` → Numerical calculations
  - `matplotlib`, `seaborn`, `plotly` → Charting (Streamlit wraps these)
  - `datetime`, `pathlib` → File/time operations

- **Project modules:**
  - `processing/` output files:
    - `trip_summaries.csv` → Trip-level metrics
    - `flagged_moments.csv` → All detected events
  - `utils/config.py` → Thresholds and parameters
  - `utils/helpers.py` → Utility functions

### **Data files needed:**
```
outputs/
  ├── trip_summaries.csv
  │   Columns: trip_id, driver_id, start_time, end_time,
  │            num_harsh_events, num_audio_events, stress_score,
  │            safety_rating, recommendation
  └── flagged_moments.csv
      Columns: trip_id, driver_id, timestamp, event_type,
               severity, confidence, details
```

### **Used by:**
- End users (drivers, managers)
- No downstream modules

---

## **🔄 Page-by-Page Workflow**

### **1. Home Dashboard (Main Page)**
```
Purpose: Overview of entire operation

Flow:
  1. Load trip_summaries.csv
  2. Calculate metrics:
     - Total trips today
     - Avg velocity
     - # drivers online
     - Total earnings
  3. Find recent issues:
     - Last 5 flagged events
     - Top 3 safety issues
  4. Show recommendations for action
  
Display:
  - Big numbers (KPIs at top): "42 trips | $847.50 earnings | 9 drivers"
  - Bar chart: "Average velocity by driver (top 5)"
  - Recent events table: "Latest flagged moments"
  - Status: "Overall fleet health: Good"
```

### **2. Performance Analysis**
```
Purpose: Detailed metrics for one driver

User selects: Driver_A from dropdown

Flow:
  1. Filter trip_summaries where driver_id = Driver_A
  2. For each trip, calculate:
     - Velocity ($/hour)
     - Safety score
     - # events
  3. Create visualizations:
     - Line chart: Velocity over 30 days
     - Bar chart: Events by type (this month)
     - Calendar: Safety rating by day
  4. Show comparisons:
     - Driver_A vs. fleet average velocity
     - Driver_A safety vs. fleet average
     
Display:
  - Stat boxes: "Avg velocity: $28/hr (fleet: $23/hr) +22%"
  - Trend line: Velocity increasing/decreasing
  - Event breakdown: 18 harsh braking, 5 rapid accel, 2 sudden turns
```

### **3. Leaderboard**
```
Purpose: Competition view - who's best?

Flow:
  1. Load all drivers
  2. Calculate metrics for each:
     - Total velocity (avg $/hour)
     - Total safety score
     - Trip count
     - Week-over-week change
  3. Sort by selected metric
  4. Identify top 10, bottom 10
  
Display:
  - Table:
    Rank | Driver | Velocity | Safety | Events | Change
    1    | Sarah  | $31/hr   | 9.2    | 8      | ↑ +2%
    2    | Mike   | $29/hr   | 8.9    | 12     | ↓ -1%
    3    | Lisa   | $27/hr   | 9.5    | 5      | → 0%
  
  - Analysis: "Sarah earns most, but Mike has fewer safety issues"
```

### **4. Driver Comparison**
```
Purpose: Answer "Why is Driver A better than Driver B?"

User selects: Driver_A and Driver_B

Flow:
  1. Load metrics for both drivers
  2. Calculate statistics:
     - Avg velocity, safety, events
     - Hourly breakdown (when do they work?)
     - Event patterns (what types?)
  3. Create side-by-side comparison
  
Display:
  | Metric | Driver_A | Driver_B | Difference |
  |--------|----------|----------|------------|
  | Velocity | $25/hr | $29/hr | Driver_B: +$4/hr |
  | Events | 22/month | 8/month | Driver_B: -14 events |
  | Safety | 8.1 | 9.3 | Driver_B: +1.2 better |
  
  Chart: Overlaid velocity trends
    Driver_A: Steady at $25/hr
    Driver_B: Increasing trend ($23→$31)
```

### **5. Driver Details**
```
Purpose: Complete profile for one driver

User selects: Driver_A

Flow:
  1. Get driver metadata
  2. Load all trips for driver:
     - trip_id, start_time, duration, earnings, events
  3. Get all flagged events for driver
  4. Calculate goal progress
  
Display:
  1. Profile section:
     - Driver ID, Name, Rating, Tenure
     - Profile picture, contact info
  
  2. Daily earnings (30 days):
     - Calendar view: Green (good day >$20/hr), Red (bad day <$15/hr)
     - Hover shows: "$23.50 earnings, 5 trips"
  
  3. Recent trips table:
     - Trip | Time | Duration | Earnings | Events | Safety
     - Trip_123 | 8:00 AM | 1.5h | $35.20 | 3 | 8.2
  
  4. All events for this driver:
     - Timestamp | Type | Severity | Details
     - 3/10 9:15 AM | Harsh brake | High | >-2.0g detected
  
  5. Goal progress:
     - Goal: Earn $500/week
     - Progress: $420/week (84%)
     - Days left: 2
     - Projected: Will reach goal if maintains current pace
  
  6. Recommendations:
     - "Improve: Reduce harsh braking (5 this week)"
     - "Warning: Safety score declining (8.5 → 7.9)"
     - "Positive: Earnings up 12% vs. last week"
```

### **6. Event Patterns**
```
Purpose: Find trends across all drivers

Flow:
  1. Load all flagged events
  2. Analyze patterns:
     - Group by hour: Which hours have most events?
     - Group by type: Which event type most common?
     - Group by date: Are events increasing over time?
     - Correlate: Do events happen around same locations?
  
Display:
  1. Heatmap: Events by hour and day
     - X-axis: Hours (0-23)
     - Y-axis: Days (Mon-Sun)
     - Color intensity: Number of events
     - Finding: "Peak events 7-9 AM (morning rush)"
  
  2. Event type breakdown (pie chart):
     - 45% Harsh braking
     - 30% Audio spikes
     - 15% Rapid acceleration
     - 10% Other
  
  3. Trend line: Events over 30 days
     - Up or down? Any pattern?
     - Finding: "Events decreasing 5% per week (improvement)"
  
  4. Correlation analysis:
     - Do harsh brake events hurt earnings?
     - Drivers with <5 events/week: $26/hr average
     - Drivers with >15 events/week: $19/hr average
     - Finding: "Events correlated with lower earnings"
```

### **7. Earnings Trends**
```
Purpose: Financial analysis for drivers/managers

Flow:
  1. Load trip data with earnings and timestamps
  2. Calculate statistics:
     - By hour: What time pays best?
     - By week: Weekly totals and averages
     - Rolling average: Velocity (4-hour window)
  3. Create forecast:
     - Past data → Model trend
     - Predict next 8 hours earnings
  
Display:
  1. Historical earnings (30 days):
     - Line chart: Daily total earnings
     - Finding: "Fridays and Saturdays earn most"
  
  2. Velocity rolling average:
     - Line chart: $/hour over time
     - Current: $24.50/hr
     - 7-day average: $23.20/hr
     - Trend: Improving (+$1/hr)
  
  3. Goal progress:
     - Target: $600/week
     - Progress: $520 earned so far (86%)
     - Time remaining: 2 days
     - Forecast: Will achieve goal (+$85)
  
  4. Best earning times:
     - Table: By hour, what's average earning?
     - 9:00-10:00 AM: $32/hr (best)
     - 12:00-1:00 PM: $28/hr (good)
     - 2:00-3:00 PM: $18/hr (slow)
```

---

## **📊 Streamlit Widgets Used**

| Widget | What it does | Example |
|--------|-------------|---------|
| `st.title()` | Big heading | Dashboard title |
| `st.metric()` | Show KPI | "Avg Velocity: $24.50/hr" |
| `st.dataframe()` | Display table | Show trips table |
| `st.line_chart()` | Line graph | Velocity over time |
| `st.bar_chart()` | Bar graph | Events by type |
| `st.selectbox()` | Dropdown to pick | Select driver |
| `st.slider()` | Pick range | Date range picker |
| `st.button()` | Click to action | "Refresh data" button |
| `st.sidebar` | Left panel | Navigation menu |
| `st.columns()` | Side-by-side layout | Two metrics next to each other |

---

## **🔧 How to Extend**

### **Add new page:**
1. Create new file: `pages/8_📱_New_Feature.py`
2. Use standard Streamlit pattern

```python
import streamlit as st
import pandas as pd

st.title("🎯 New Feature Name")

# Load data
summaries = pd.read_csv('outputs/trip_summaries.csv')

# User input
driver = st.selectbox("Select driver", summaries['driver_id'].unique())

# Filter data
driver_data = summaries[summaries['driver_id'] == driver]

# Display
st.dataframe(driver_data)
st.line_chart(driver_data[['earnings']])
```

3. Streamlit auto-discovers it! No registration needed.

### **Add new visualization:**
```python
# Instead of:
st.bar_chart(data)

# Can use Plotly for more control:
import plotly.express as px
fig = px.bar(data, x='driver', y='earnings')
st.plotly_chart(fig)
```

### **Add real-time updates:**
```python
# Auto-refresh every 30 seconds
import streamlit as st
import time

st.autorefresh(interval=30000)  # milliseconds

st.write("Last updated:", pd.Timestamp.now())
```

---

## **⚠️ Common Issues & Solutions**

### **Issue: Dashboard shows old data**
**Solution:** Streamlit caches data. Clear cache: `st.cache_data.clear()` or use `--logger.level=debug`

### **Issue: Page is slow, taking 10 seconds to load**
**Solution:** Add caching to expensive operations
```python
@st.cache_data
def load_data():
    return pd.read_csv('...')
```

### **Issue: Chart not displaying correctly**
**Solution:** Ensure data format is right (numeric columns, no NaN)
```python
data['earnings'] = pd.to_numeric(data['earnings'])
data = data.dropna()
```

### **Issue: Dropdown shows too many options (1000 drivers)**
**Solution:** Add search capability or pagination
```python
driver_name = st.selectbox("Search driver", drivers, max_options=20)
```

---

## **✅ Success Criteria**

Dashboard works well if:
- ✅ All pages load in <3 seconds
- ✅ User can navigate between pages easily
- ✅ Filters (date, driver, etc.) work correctly
- ✅ Charts display accurate data
- ✅ Mobile-friendly layout (sidebar collapses on small screens)
- ✅ Data updates when new trip is added
- ✅ No error messages shown to users
- ✅ Recommendations are specific and actionable

---

## **🔗 Integration Map**

```
app.py (main entry point)
  ├─→ Load trip_summaries.csv
  ├─→ Load flagged_moments.csv
  └─→ Set up sidebar

Sidebar navigation
  ├─→ pages/1_🏠_Dashboard.py (overview)
  ├─→ pages/2_📊_Performance_Analysis.py (individual driver)
  ├─→ pages/3_🏆_Leaderboard.py (rankings)
  ├─→ pages/4_👥_Driver_Comparison.py (compare 2 drivers)
  ├─→ pages/5_🔍_Driver_Details.py (full profile)
  ├─→ pages/6_⚡_Event_Patterns.py (trends)
  └─→ pages/7_💎_Earnings_Trends.py (financial)

Each page:
  ├─→ Reads from CSVs (trip_summaries, flagged_moments)
  ├─→ Uses config.py for thresholds
  ├─→ Uses helpers.py for utilities
  └─→ Displays interactive charts and tables
```

---

## **📝 Dashboard Workflow Summary**

```
User visits website
  ↓
Browser loads app.py
  ↓
Streamlit displays sidebar with 7 page options
  ↓
User clicks page (e.g., "Performance Analysis")
  ↓
Streamlit runs that page's Python script
  ↓
Script loads data from CSVs
  ↓
Script creates visualizations
  ↓
Dashboard displays to user
  ↓
User interacts (selects driver, changes filter)
  ↓
Streamlit re-runs script with new parameters
  ↓
Display updates live (no page refresh needed)
```

---

## **🎨 Visual Hierarchy**

```
Header (st.title)
  ├─→ Big KPI boxes (st.metric)
  │   ├─ Total trips: 42
  │   ├─ Avg velocity: $24/hr
  │   └─ Fleet health: Good
  │
  ├─→ Charts (st.line_chart, st.bar_chart)
  │   ├─ Velocity trend
  │   ├─ Event breakdown
  │   └─ Safety distribution
  │
  ├─→ Tables (st.dataframe)
  │   ├─ Trip listing
  │   ├─ Event details
  │   └─ Rankings
  │
  └─→ Recommendations (st.info, st.warning)
      ├─ "Consider break after 4 hours"
      ├─ "Harsh braking: 8 events this week"
      └─ "Good news: +12% earnings vs. last week"
```
