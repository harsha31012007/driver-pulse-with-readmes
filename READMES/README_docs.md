# 📁 docs/ — Architecture, Design & Planning

## **📌 Folder Purpose**

This folder contains high-level documentation about the project:
- **System architecture** → How components fit together
- **Design decisions** → Why things were built this way
- **Project changelog** → What's been done, what's planned

**Explains the "big picture" and reasoning behind Engineer Pulse.**

---

## **📂 Files in This Folder**

### **1. `ARCHITECTURE.md`**
- **Purpose:** Technical overview of system design
- **Contains:**
  - System block diagram
  - Data flow from input to output
  - Module relationships (dependencies)
  - Technology stack choices
  - Processing pipeline stages
  - System constraints and assumptions
- **Audience:** Engineers, technical decision makers
- **Key sections:** Component overview, data model, integration points

### **2. `design_document.md`**
- **Purpose:** Rationale for major design decisions
- **Contains:**
  - Why each technology was chosen (Python vs. C++, Streamlit vs. React, etc.)
  - Why each algorithm was selected (Savitzky-Golay vs. alternatives)
  - Tradeoffs we made (accuracy vs. speed, complexity vs. features)
  - Extensibility considerations (how to add new features)
  - Known limitations (what we can't do)
- **Audience:** Product managers, future developers
- **Key sections:** Decision matrix, rationale, alternatives considered

### **3. `progress_log.md`**
- **Purpose:** Project status and roadmap
- **Contains:**
  - Completed features and milestones
  - Current status (beta, production, etc.)
  - Known bugs and limitations
  - Planned features (next version)
  - Version history and changelog
- **Audience:** All stakeholders
- **Key sections:** Milestones, current phase, next steps

### **4. `__init__.py`**
- Makes this a Python package (though docs are just markdown files)

---

## **⚙️ Overall Documentation Functionality**

### **Why have documentation?**

```
Without documentation:
  - New developer joins: "I don't understand the architecture"
  - Manager asks: "Why did we choose Streamlit?"
  - User issues bug: "No one knows how to fix this"
  - Project stalls when original author leaves
  
With documentation:
  - New developer reads ARCHITECTURE.md → Understands flow in 1 hour
  - Manager reads design_document.md → Knows tradeoffs made
  - Future maintainer reads progress_log.md → Knows history and next steps
  - Project continues even if original team leaves
```

---

## **📄 ARCHITECTURE.md Deep Dive**

### **What it explains:**

#### **System Overview**
Shows high-level organization:
```
Driver Pulse System
├─ Input: Raw sensor data (accelerometer, audio)
├─ Processing stages (7 steps)
├─ Output: Actionable insights
└─ Visualization: Web dashboard
```

#### **Data Flow**
```
CSV files (raw data)
    ↓ [data_ingestion/]
Loaded & validated
    ↓ [data_ingestion/ cleaning]
Clean, normalized data
    ↓ [signal_processing/]
Events detected & classified
    ↓ [event_fusion/]
Multi-signal confidence analysis
    ↓ [earnings_forecast/]
Velocity & goal predictions
    ↓ [processing/]
Human-readable outputs
    ↓ [dashboard/]
Visual presentation to users
```

#### **Module Dependencies**
```
main.py (orchestrator)
  ├─→ depends on: data_ingestion/
  ├─→ depends on: signal_processing/
  ├─→ depends on: event_fusion/
  ├─→ depends on: earnings_forecast/
  ├─→ depends on: processing/
  └─→ depends on: utils/

signal_processing/
  ├─→ depends on: utils/
  └─→ depends on: data_ingestion/

dashboard/
  ├─→ depends on: processing/ outputs
  ├─→ depends on: utils/
  └─→ independent (read-only, no feedback)
```

#### **Technology Stack Rationale**
```
Language: Python
  Why: Data science libraries (Pandas, NumPy, SciPy)
  Alternative: Java (slower, more complex)
  
Data processing: Pandas
  Why: Easy grouping, filtering, time series
  Alternative: Raw lists (slower, more code)
  
Signal processing: SciPy
  Why: Proven algorithms in signal library
  Alternative: NumPy FFT only (less feature-rich)
  
Web framework: Streamlit
  Why: Rapid development, interactive widgets
  Alternative: React+Flask (weeks to build vs. days)
  
Storage: CSV files
  Why: Simple, human-readable, Excel-compatible
  Alternative: SQL database (overkill for current scale)
```

#### **System Constraints**
```
Input constraints:
  - Accelerometer data: 10 samples/second max
  - Audio data: Mono only, 44kHz sampling
  - Timestamp precision: 1 second

Processing constraints:
  - Real-time requirement: NOT required (batch processing OK)
  - Latency tolerance: Can report events 1-2 hours later
  - Scalability: Currently handles ~1000 drivers

Output constraints:
  - Dashboard refresh: Every 30 seconds OK (not real-time)
  - Report format: CSV only (no binary formats)
```

---

## **🎯 design_document.md Deep Dive**

### **Major Design Decisions & Rationale**

#### **Decision 1: 3-Stage Signal Filtering**
```
Decision: Use Median → Savitzky-Golay → EMA filters

Why 3 stages?
  Stage 1 (Median): Remove spikes/outliers
    → Fast, simple, effective for sensor noise
  
  Stage 2 (Savitzky-Golay): Smooth while preserving edges
    → Keeps sharp transitions (important for braking detection)
    → Better than simple averaging (loses sharp peaks)
  
  Stage 3 (EMA): Exponential Moving Average
    → Weights recent data more (recent is more relevant)
    → Responds to changes quickly
  
Alternative: Single low-pass filter
  ✗ Too aggressive, misses braking events
  
Alternative: Machine learning (neural network)
  ✗ Overkill, hard to interpret, needs training data
```

#### **Decision 2: 60-40 Signal Weighting**
```
Decision: 60% accelerometer, 40% audio for event fusion

Why this split?
  Accelerometer: More reliable
    - Direct measurement of motion
    - Less affected by environment
    - Clear thresholds (e.g., <-2.0g = harsh brake)
  
  Audio: Useful but noisy
    - Can't distinguish between different events
    - Affected by music, other noise
    - Less precise boundaries
  
  Result: Trust accelerometer more (60%) but confirm with audio (40%)
  
Example:
  - Accelerometer says: "Harsh brake" (confidence 0.8)
  - Audio says: "Loud noise" (confidence 0.6)
  - Fused confidence: 0.6 × 0.8 + 0.4 × 0.6 = 0.72
  - Result: "Harsh brake" at confidence 72% ✓
  
Alternative: 50-50 weighting
  ✗ Gives audio equal weight to accelerometer (misleading)
  
Alternative: 100% accelerometer only
  ✗ Loses contextual info from audio
```

#### **Decision 3: Rolling Window for Velocity**
```
Decision: Calculate $/hour using 4-hour rolling window

Why 4 hours?
  - Longer window (8 hours): Too slow to react to changes
    → Can't see daily pattern shifts
  - Shorter window (1 hour): Too noisy
    → Reflects single luck, not true earning ability
  - 4 hours: Sweet spot
    → Responsive (detects changes within day)
    → Stable (smooths out single-trip noise)

Why rolling (continuous) not bucketed (fixed 8 AM - 12 PM)?
  Rolling:
    - Smooth transitions
    - No artificial jumps at hour boundaries
  
  Bucketed:
    - Metrics clear for reporting
    - But creates artificial gaps
  
  Chose: Rolling because drivers want to see smooth progress
```

#### **Decision 4: CSV Output Format**
```
Decision: Store outputs in CSV (comma-separated values)

Why CSV?
  - Human-readable (open in Excel or text editor)
  - Simple format (easy to parse)
  - Spreadsheet-compatible (business users happy)
  - No database setup needed
  - Portable (works on any OS)

Why not database?
  - Current usage: Small scale (~1000 drivers)
  - CSV sufficient for this scale
  - SQL database overhead not justified yet
  - Trade-off: Simple now, upgrade later if needed

Why not binary format?
  - Can't inspect the data
  - Need custom tools to read
  - Not portable
```

#### **Decision 5: Fail-Fast Pattern in Data Validation**
```
Decision: Stop immediately if data is bad (fail-fast)

Why?
  - Bad data → Garbage output
  - Better to fail early than produce misleading results
  - Helps identify data issues immediately

Example:
  if 'timestamp' not in df.columns:
      raise ValueError("Missing 'timestamp' column")  # Stop here
      # Don't continue processing bad data
  
Alternative: Try to continue with partial data
  ✗ Produces misleading analysis
  ✗ Harder to debug (errors far from source)
  
Alternative: Silently skip bad records
  ✗ User doesn't know what data is missing
```

#### **Trade-offs Made**
```
1. Simplicity vs. Accuracy
   Trade-off: Chose simplicity
   Why: Easy to understand, modify, and debug
   Cost: Might miss some edge cases
   
2. Speed vs. Accuracy (in filtering)
   Trade-off: Chose accuracy
   Why: Users value correct detection over fast detection
   Cost: Pipeline takes 5 minutes instead of 1 minute
   
3. Generality vs. Specificity (in recommendations)
   Trade-off: Chose specificity
   Why: "Reduce harsh braking" beats generic "Improve safety"
   Cost: Requires more rules/maintenance
```

---

## **📊 progress_log.md Deep Dive**

### **Project History & Roadmap**

#### **Phase 1: MVP (Complete)**
```
✅ Core pipeline working
✅ Basic signal processing
✅ CSV output
✅ Simple velocity calculation
Status: Completed March 2024
Duration: 4 weeks
```

#### **Phase 2: Refinements (Complete)**
```
✅ Three-stage filtering implemented
✅ Event fusion with confidence scoring
✅ Goal prediction algorithm
✅ Basic Streamlit dashboard
Status: Completed June 2024
Duration: 3 months
```

#### **Phase 3: Production Hardening (In Progress)**
```
⚙️ Performance optimization
⚙️ Error handling & logging
⚙️ Dashboard polish
⚙️ Documentation
Estimated: September 2024
```

#### **Phase 4: Advanced Features (Planned)**
```
🔲 Real-time processing (streaming)
🔲 Geographic analysis (maps)
🔲 Predictive maintenance (forecast vehicle issues)
🔲 Peer comparison analytics
🔲 Mobile app
Estimated: Q4 2024
```

#### **Known Issues**
```
Bug: Audio analysis misses whistle sounds
  Severity: Low
  Workaround: Manual review of quiet trips
  Fix: Upgrade FFT window size
  
Bug: Velocity calculation incorrect for trip < 1 hour
  Severity: Medium
  Workaround: Use 8+ hour aggregates
  Fix: Add minimum duration validation
  
Limitation: No geographic support yet
  Impact: Can't identify unsafe locations
  Timeline: Phase 4
  
Limitation: Dashboard only shows last 30 days
  Impact: Long-term trends not visible
  Timeline: Phase 3
```

#### **Next Priorities**
```
1. Dashboard speed optimization (currently 3 sec load)
2. Add geographic filtering to event patterns
3. Improve audio event detection (false positives)
4. Add email alerts for safety issues
5. Create driver mobile app
```

---

## **🔗 How These Docs Interconnect**

### **Reading Guide for Different Audiences**

#### **For New Developers:**
1. Start: ARCHITECTURE.md → Understand overall system
2. Then: design_document.md → Learn "why" behind decisions
3. Finally: CODE_EXPLANATIONS (in READMES folder) → Deep understanding

#### **For Product Managers:**
1. Start: progress_log.md → Current status and roadmap
2. Then: design_document.md → Understand trade-offs made
3. Reference: ARCHITECTURE.md → For technical questions

#### **For Future Maintainers:**
1. Start: progress_log.md → Learn project history
2. Then: ARCHITECTURE.md → Understand current structure
3. Reference: design_document.md → Know why things are designed this way

#### **For Stakeholders/Investors:**
1. Start: progress_log.md → Completed features and timeline
2. Then: design_document.md → Technical credibility
3. Reference: ARCHITECTURE.md → Shows system quality

---

## **📝 Documentation Maintenance**

### **Who should update these docs?**

| Document | When to update | Responsible |
|----------|---|---|
| ARCHITECTURE.md | After major code changes | Lead engineer |
| design_document.md | When making new design decisions | Architect |
| progress_log.md | At end of each sprint | Project manager |

### **How to update:**

```
1. ARCHITECTURE.md changes:
   - If adding new module: Add to dependency diagram
   - If changing data flow: Update flow chart
   - If removing feature: Remove from architecture
   
2. design_document.md changes:
   - If choosing new tool: Document decision and rationale
   - If changing algorithm: Explain why old way didn't work
   - If modifying thresholds: Document why new values are better
   
3. progress_log.md changes:
   - End of each week: Add completed items
   - End of each sprint: Update phase progress
   - When discovering bug: Add to "Known Issues"
```

---

## **✅ Success Criteria**

Documentation works well if:
- ✅ New developer can understand system in <2 hours
- ✅ All design decisions have clear rationale
- ✅ Architecture diagram is accurate and current
- ✅ Progress log is up-to-date (updated at least weekly)
- ✅ Any architectural change is documented before or after implementation
- ✅ Known bugs listed with severity and workaround
- ✅ Future maintainer can reason about system without original team

---

## **🔗 Integration Map**

```
docs/ (documentation)
├─→ ARCHITECTURE.md
│   └─→ Describes structure of entire system
│       └─→ References all modules in project
│
├─→ design_document.md
│   └─→ Explains choices made in design
│       └─→ References specific decisions affecting code
│
└─→ progress_log.md
    └─→ Tracks what's been built and what's planned
        └─→ Should align with actual code status
```

---

## **📚 Key Concepts in Documentation**

| Concept | Explanation |
|---------|-------------|
| Architecture | How system components fit together |
| Design decision | Choice about "how" to build something |
| Trade-off | Choosing one benefit while accepting a cost |
| Rationale | Reason WHY a decision was made |
| Constraint | Boundary on what system can do |
| Scalability | Can system handle more drivers/data? |
| Extensibility | Can system easily add new features? |
| Technical debt | Shortcuts taken that need repaying later |

---

## **💡 Real-World Example: Architecture → Design → Progress**

### **Real scenario: Adding real-time alerts**

**Step 1: Update ARCHITECTURE.md**
```
Before: "Dashboard refreshes every 30 seconds"
After: "Streaming processor sends alerts to mobile in real-time"

Add new component to diagram:
  Alert Engine → Streaming to users
```

**Step 2: Update design_document.md**
```
Decision: Real-time vs. batch alerts
Rationale: Driver needs immediate notice if harsh braking detected
Trade-off: More complex system (streaming vs. batch)
Why worth it: Safety-critical feature
```

**Step 3: Update progress_log.md**
```
Phase 4 item: "Real-time alerts" 
Status: In progress
Estimated completion: October 1, 2024
```

---

## **🎯 Documentation Philosophy**

```
Good documentation:
  - Explains WHY, not just WHAT
  - Uses clear language, not jargon
  - Shows alternatives considered
  - Keeps rationale with the decision
  - Updates when reality changes
  - Accessible to developers joining tomorrow

Bad documentation:
  - Out of date
  - Vague ("use Streamlit because it's cool")
  - No rationale (only facts)
  - Scattered across multiple files/slack
  - Too detailed (50 pages on implementation)
  - Only in code comments (not in docs/)
```
