# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Garmin Training Insights is a desktop application for Garmin Forerunner 965 users that provides advanced, personalized training analytics. The app runs as a taskbar application (like Discord/Spotify) and uses machine learning to transform raw Garmin data into actionable training insights.

**Data Source**: Garmin Express app on Windows PC provides access to FIT files and synchronized watch data.

## Core Use Cases

### 1. Personal Training Response Model
Builds a personalized fitness-fatigue model predicting how your body responds to training load over time. Uses historical training load, HR, pace, and performance data to fit a continuously updating model. Displays fitness/fatigue/readiness curves with predictions and taper guidance based on individual adaptation rates.

### 2. HRV-Driven Daily Training Recommendations
Provides daily training intensity recommendations based on HRV baseline, sleep quality, resting HR, and recent training stress. Uses rolling HRV averages and deviations from baseline to classify readiness state. Displays actionable guidance like "high-intensity OK" or "Zone 2 only."

### 3. Injury Risk via Biomechanical Drift Detection
Monitors long-term changes in running form to detect injury risk before symptoms appear. Tracks ground contact time asymmetry, cadence variability, stride length drift, and vertical oscillation using change-point and drift-detection algorithms. Shows weekly risk indicators with specific alerts.

### 4. Sleep-to-Performance Feedback Loop
Quantifies how sleep aspects (deep sleep, REM, total duration, efficiency) affect next-day training quality. Uses regression/tree-based models to learn which sleep metrics predict performance outcomes like pace at target HR. Provides next-day training adjustments based on sleep patterns.

### 5. Multi-Modal Anomaly Detection
Early-warning system detecting unusual signal combinations across HRV, resting HR, sleep quality, training load, and biomechanics. Uses unsupervised anomaly detection (Isolation Forest, distance-based scoring) to identify abnormal days. Visualizes anomaly days on calendar with likely cause classification and recovery recommendations.

## Architecture

### Tech Stack
- **Frontend**: Electron + React + TypeScript
  - System tray integration for taskbar presence
  - React for component-based UI
  - Recharts/D3.js for data visualization

- **Backend**: Python (FastAPI or Flask)
  - ML model training and inference
  - Data processing and feature engineering
  - FIT file parsing (python-fitparse)

- **ML Libraries**: scikit-learn, pandas, numpy, scipy, statsmodels
  - Fitness-fatigue modeling (exponential decay models)
  - Anomaly detection (Isolation Forest)
  - Time-series analysis (change-point detection)
  - Regression models (sleep-performance correlation)

- **Database**: SQLite (local, embedded)
  - Time-series training data
  - Historical metrics and baselines
  - Model checkpoints and predictions

- **Communication**: REST API or IPC between Electron and Python service

### Data Flow
1. Garmin Express syncs watch data to local PC
2. Python backend parses FIT files and ingests data
3. ML models process historical data to build baselines and predictions
4. FastAPI serves processed insights to Electron frontend
5. React UI displays visualizations and recommendations
6. SQLite stores all historical data and model state

## Development Commands

**Note**: Commands will be added as project scaffolding is created.

Expected workflow:
```bash
# Install frontend dependencies
npm install

# Install backend dependencies
pip install -e ".[dev]"

# Run development mode
npm run dev          # Electron app with hot reload
python -m backend    # Python ML service

# Run tests
npm test            # Frontend tests
pytest              # Backend tests

# Build production app
npm run build       # Package Electron app
```

## Key Development Considerations

### Data Ingestion
- Garmin FIT files contain activity, sleep, HRV, and biomechanical data
- Files typically located in: `C:\ProgramData\Garmin\GarminConnect\` or user's Garmin folder
- Use `python-fitparse` library for parsing FIT binary format
- Handle incremental updates (only process new files since last sync)

### ML Model Persistence
- Models must persist between app sessions
- Store trained model checkpoints in SQLite or local files
- Implement incremental learning as new data arrives
- Maintain rolling baselines (e.g., 30-day HRV average)

### Time-Series Handling
- Most features operate on time-series data with varying granularity
- Activity data: per-session
- Sleep data: nightly
- HRV/resting HR: daily
- Biomechanics: per-run averages
- Use pandas for resampling and alignment

### Statistical Methods
- **Fitness-Fatigue Model**: Exponential weighted moving averages with dual time constants
- **HRV Baseline**: Rolling mean + standard deviation for deviation scoring
- **Drift Detection**: CUSUM or PELT algorithms for change-point detection
- **Anomaly Detection**: Isolation Forest on multi-dimensional daily feature vectors
- **Sleep-Performance**: Random Forest or Linear Regression with cross-validation

### UI/UX Priorities
- Dashboard must load in <2 seconds even with months of data
- Real-time updates when new Garmin data syncs
- Clear visual hierarchy: readiness score → detailed metrics → historical trends
- Color-coded risk indicators (green/yellow/red)
- Tooltips explaining all metrics and recommendations

## Optimal Subagent Usage

**Phase 1 - Foundation** (start here):
- `electron-pro`: Desktop app setup, system tray integration
- `data-engineer`: Garmin data ingestion pipeline, FIT file parsing
- `data-scientist`: Implement HRV-driven recommendations (Use Case #2) as proof of concept

**Phase 2 - Core ML Features**:
- `machine-learning-engineer`: Model training pipelines, inference optimization
- `python-pro`: Backend service architecture, data processing
- `typescript-pro`: Frontend components, state management
- `database-administrator`: SQLite schema optimization for time-series queries

**Phase 3 - Advanced Features**:
- `ui-designer`: Dashboard design, visualization patterns
- `fullstack-developer`: System integration, end-to-end feature implementation
- `performance-engineer`: ML inference optimization, query performance

**Phase 4 - Polish**:
- `api-designer`: Clean API contracts between frontend/backend
- `test-automator`: ML model accuracy testing, data pipeline integrity
- `security-auditor`: Secure local data storage

## Default Mode

Subagents operate in **architect mode** by default, focusing on:
- Understanding requirements before implementation
- Presenting architectural options with trade-offs
- Respecting existing patterns and conventions
- Asking clarifying questions when ambiguous
- Documenting decisions in code and CLAUDE.md

## Subagent Permissions

Each subagent has designated areas of responsibility to prevent conflicts:

**Frontend Subagents** (`electron-pro`, `typescript-pro`, `ui-designer`):
- `/src/renderer/**` - React components and UI logic
- `/src/main/**` - Electron main process
- `/src/preload/**` - Preload scripts for IPC
- `/public/**` - Static assets
- `package.json`, `tsconfig.json`, `vite.config.ts`

**Backend Subagents** (`python-pro`, `api-designer`):
- `/src/backend/**` - FastAPI service
- `/src/api/**` - REST endpoints
- `requirements.txt`, `pyproject.toml`

**Data & ML Subagents** (`data-engineer`, `data-scientist`, `machine-learning-engineer`):
- `/src/ml/**` - ML models and training pipelines
- `/src/data/**` - Data processing and ETL
- `/notebooks/**` - Jupyter notebooks for exploration
- `/data/**` - Local data storage (read-only)

**Database Subagents** (`database-administrator`):
- `/src/database/**` - Database schema and migrations
- `/migrations/**` - Alembic or similar migration files
- Database configuration files

**Full-Stack Subagents** (`fullstack-developer`, `performance-engineer`):
- Cross-cutting access to integrate components
- Coordination between frontend/backend boundaries
- Performance profiling across entire stack

**Testing & Security** (`test-automator`, `security-auditor`):
- `/tests/**` - All test files
- `/test-int/**` - Integration tests
- Security configurations and audits across all directories

## Inter-Agent Communication

Subagents follow these protocols for effective collaboration:

### Documentation Standards
- **Always update CLAUDE.md** when making architectural decisions
- Document new patterns in relevant sections
- Note dependencies between components
- Update development commands when adding new workflows

### Decision Making
- Present numbered options when multiple approaches exist
- Explain trade-offs for each option (performance, maintainability, complexity)
- Defer to user for product decisions
- Make technical decisions autonomously when best practice is clear

### Code Consistency
- **Respect existing patterns** - do not introduce new patterns without justification
- Match naming conventions already in use
- Follow established project structure
- Use same libraries/frameworks as existing code

### Handoffs Between Subagents
When one subagent's work depends on another:
1. Clearly state dependencies in comments or documentation
2. Define interface contracts (API endpoints, function signatures)
3. Create placeholder implementations if needed
4. Update CLAUDE.md with integration points

### Knowledge Sharing
Information that must persist across sessions:
- Architecture decisions → Document in **Critical Technical Decisions**
- New dependencies → Update **Tech Stack** section
- Build/test changes → Update **Development Commands**
- Code patterns → Add to **Key Development Considerations**
- Integration discoveries → Add to **Notes for Future Claude Instances**

### Status Communication
Subagents should communicate progress:
```json
{
  "agent": "data-engineer",
  "status": "implementing",
  "progress": ["FIT file parser", "SQLite schema", "Ingestion pipeline"],
  "blockers": ["Need HRV data structure from data-scientist"],
  "next_agent": "data-scientist"
}
```

## Development Phases

### Phase 1: Foundation (Weeks 1-2)
1. Scaffold Electron app with React + TypeScript
2. Set up Python FastAPI backend
3. Implement FIT file parser and basic data ingestion
4. Create SQLite schema for time-series data
5. Build simple dashboard showing raw metrics

### Phase 2: First Use Case (Weeks 3-4)
1. Implement HRV baseline calculation (rolling averages)
2. Build readiness scoring algorithm
3. Create daily recommendation logic
4. Design readiness card UI component
5. Test with real Garmin data

### Phase 3: Expand ML Features (Weeks 5-8)
1. Fitness-fatigue modeling (Use Case #1)
2. Biomechanical drift detection (Use Case #3)
3. Sleep-performance correlation (Use Case #4)
4. Multi-modal anomaly detection (Use Case #5)

### Phase 4: Production Ready (Weeks 9-10)
1. Auto-update mechanism
2. Performance optimization
3. Error handling and logging
4. User onboarding flow
5. Production build and packaging

## Critical Technical Decisions

### Electron Process Architecture
- **Main Process**: Python FastAPI service spawned as child process, system tray management
- **Renderer Process**: React app communicating with FastAPI via REST
- Benefits: Python runs isolated, can restart backend without frontend crash

### Model Update Strategy
- **Batch**: Nightly re-training on full historical data
- **Incremental**: Update baselines daily with new data points
- Trade-off: Batch is accurate but slow; incremental is fast but may drift

### Data Privacy
- All data stored locally on user's PC
- No cloud sync or telemetry (unless explicitly added later)
- User owns their training data completely

## Notes for Future Claude Instances

- The Garmin Forerunner 965 supports advanced running dynamics (ground contact time balance, vertical oscillation, etc.)
- FIT files are binary; do not attempt to parse manually
- HRV data from Garmin uses rMSSD (root mean square of successive differences)
- Training load metrics use FirstBeat algorithms - may need reverse engineering
- Focus on interpretability: users need to understand WHY recommendations are made
- Avoid over-fitting: models should generalize across training phases (base, build, taper)
