# Group Contribution Analyzer (GCA)

An AI-powered system that measures fair, explainable contribution percentages for GitHub-based team/college projects. It ingests repository activity, performs ML- and rules-driven analysis, resists gaming (last‑minute spam, README-only edits), and presents interactive visualizations.

---

## 1. Architecture Overview

Monorepo structure:
- client/ — React SPA (Vite + Tailwind + shadcn/ui). Routes in client/pages.
- server/ — Express API. Orchestrates GitHub → MongoDB → ML and returns results to UI.
- shared/ — TypeScript types shared by client and server (AnalysisResult, ContributorRaw, etc.).
- ml-model/ — FastAPI ML service with trained Random Forest models for contributor classification.
- group-contribution-analyzer/ — Standalone sample with Next.js and FastAPI reference (not used in this SPA runtime, but illustrates intended production layout).

Key flows:
1) Frontend asks server /api/analyze?repo=owner/repo
2) Server fetches GitHub commit details, stores raw data in MongoDB, calls ML service (or uses built‑in Node fallback)
3) ML service computes contribution percentages using trained Random Forest models, predicts clusters and flags with confidence scores; server persists and returns results
4) Frontend renders: contribution pie, per-user timeline, detailed per-user stats

---

## 2. Data Ingestion (GitHub REST API v3)
For each commit we collect:
- Author (name, email when available)
- Stats: additions, deletions
- Files modified (full paths)
- Timestamps

Derived per contributor:
- commits (count)
- lines_added
- lines_deleted
- files (unique list)
- timestamps (ISO)

We paginate commit lists and then fetch the commit detail endpoint for accurate file lists and diff stats.

---

## 3. Feature Engineering and Scoring

### 3.1 Base Code Contribution
code_contrib = max(lines_added,0) − 0.3·max(lines_deleted,0) + 5·commits

Rationale: deletions are not strongly punitive (refactors), commits get a modest baseline weight.

### 3.2 File Importance Weighting
We adjust contribution by the mean importance of files edited to prevent gaming via low-value files:
- Very low weight (≈0.2): README, docs/, LICENSE, CHANGES/CHANGELOG, .md/.mdx
- Low (≈0.3–0.5): CSV/TXT; tests (.test., .spec., /tests) are valuable but less than core code
- Medium (≈0.4): config/lock files (.json, .yaml/.yml, .toml, lockfiles)
- High (≈0.6): styles (.css/.scss)
- Highest (1.0): core code (.ts/.tsx/.js/.jsx/.py/.java/.go/.rb/.php)

file_importance = mean(file_weight(path) for path in files)

This curbs README-only or docs-only manipulations and promotes substantive code changes.

### 3.3 Temporal Features
We extract time-based patterns to identify contribution behavior:
- active_days: Count of unique days with commits
- project_duration: Total days from first to last commit
- commit_concentration_end: Percentage of commits in the final 20% of project timeline
- time_coverage: active_days / project_duration

These features help the ML models distinguish between steady contributors and those who work in bursts.

### 3.4 Weighted Contribution Calculation
adjusted_code = code_contrib × file_importance

We normalize adjusted scores across all contributors to derive contribution percentages:

percent_i = adjusted_i / sum(adjusted_all) × 100

---

## 4. Machine Learning Models

### 4.1 Cluster Classification (Core/Moderate/Minor)
**Model**: Random Forest Classifier (supervised learning)

**Training Data**: 194 labeled examples covering diverse contribution patterns

**Features**:
- contribution_percentage (primary feature)
- commits
- lines_added
- lines_deleted
- files_changed
- active_days
- file_importance
- code_contrib
- norm_score

**Output**: Predicts contributor tier with confidence score
- Core: High-impact contributors (typically >60% contribution)
- Moderate: Mid-level contributors (typically 20-60%)
- Minor: Small contributors (typically <20%)

**Training Accuracy**: 100%

**Feature Importance**:
1. contribution_percentage (26.1%)
2. norm_score (19.7%)
3. lines_added (19.5%)

### 4.2 Flag Classification (Steady/Occasional/Last-minute)
**Model**: Random Forest Classifier (supervised learning)

**Training Data**: Same 194 labeled examples with temporal behavior labels

**Features**:
- commits
- active_days
- project_duration
- commit_concentration_end (% commits in final 20% of timeline)
- contribution_percentage
- code_contrib

**Output**: Predicts contribution pattern with confidence score
- ✅ Steady: Consistent activity throughout project duration
- 🟡 Occasional: Sporadic contributions with gaps
- ⚠️ Last-minute: High concentration of work near project deadline

**Training Accuracy**: 100%

**Feature Importance**:
1. active_days (32.5%)
2. commit_concentration_end (32.0%)
3. commits (12.3%)

### 4.3 Fallback Rules
If ML models are unavailable, rule-based fallback logic applies:

**Cluster Fallback**:
- Core: contribution_percentage ≥ 60%
- Moderate: contribution_percentage ≥ 20%
- Minor: contribution_percentage < 20%

**Flag Fallback**:
- Last-minute: commit_concentration_end ≥ 60% OR (active_days ≤ 2 AND project_duration > 7)
- Steady: active_days / project_duration > 0.3
- Occasional: Otherwise

---

## 5. Time-Series & Visualizations
- Per-user timeline: commits per day for each contributor, so you can see who is steady vs. dumping.
- Contribution pie: shows percentage shares; zero-percent contributors are hidden from the chart.
- Detailed per-user card: commits, lines added, lines deleted, files changed (with preview, e.g., "…, etc." when many).
- Cluster-based filtering: View contributors by All/Core/Moderate/Minor tabs

---

## 6. AI Contributor Search (Greedy Best-First)

### Overview
- Enables domain-focused expert discovery directly in the UI.
- Accepts a repository (owner/repo) plus a free-form domain keyword (e.g., "frontend", "api", "cloud").
- Primary algorithm runs in the FastAPI service; Express includes a SQL-free Node fallback to keep results flowing even if the ML service cannot be reached (e.g., in restricted sandbox environments).

### Heuristic Scoring Components (0–1 before scaling to %)
1. **Domain File Ratio (45%)** – proportion of files edited that match the inferred domain patterns.
2. **File Importance Weight (20%)** – mean semantic weight of touched files (code vs. docs/tests/etc.).
3. **Commit Intensity (20%)** – contributor commits relative to max contributor commits.
4. **Recent Activity Score (10%)** – recency + consistency over project span.
5. **Keyword Boost (5%)** – fraction of edited files whose paths contain raw search tokens.

Final relevance percentage = weighted heuristic score × 100.

### Output Fields Rendered in UI
- `name`, `login`, `profile_url`, `avatar_url`
- `match_percentage` (relevance), `domain_files` / `total_files`
- `domain_commits` / `total_commits`, lines added/deleted
- `recent_activity_score` (0–100 after ×100) and `keyword_score` (0–100 after ×100)

### Fallback Behavior
- If FastAPI responds with an error or is unreachable, Express logs the failure, switches to the built-in greedy search (`greedyContributorSearch`), and returns results marked with `source: "fallback"` + explanatory message.
- The React client surfaces the active algorithm and source so operators know whether ML or fallback produced the ranking.

---

## 7. API Surface (Express)
- GET /api/fetch-repo-data?repo=owner/repo — Raw GitHub aggregation (preview/debug)
- POST /api/store-data — Persist raw aggregation into MongoDB
- POST /api/analyze — Full workflow (fetch → store → ML prediction → persist → return AnalysisResult)
- POST /api/search-contributors — AI Contributor Search bridge (validates repo, fetches contributors if missing, proxies to FastAPI or Node fallback)
- GET /api/results?repo=owner/repo — Latest saved AnalysisResult

Stored collections (MongoDB Atlas): repositories, contributions, results.

---

## 8. ML Service (FastAPI)

### Architecture
**Framework**: FastAPI with scikit-learn Random Forest models

**Model Files**:
- `model_cluster.pkl` — Cluster classification model
- `model_scaler.pkl` — Feature scaler for cluster model
- `model_metadata.json` — Cluster label mappings
- `model_flag.pkl` — Flag classification model
- `model_flag_scaler.pkl` — Feature scaler for flag model
- `model_flag_metadata.json` — Flag label mappings

### Training Pipeline
**Script**: `train_cluster_model.py`

**Process**:
1. Load training data from `cluster_training_data.csv` (194 samples)
2. Standardize features using StandardScaler
3. Train two separate Random Forest classifiers (n_estimators=100, max_depth=10)
4. Serialize models using joblib
5. Save feature importance and label mappings

**Retraining**: Run `python train_cluster_model.py` to retrain models on updated training data

### Prediction Pipeline
**Endpoint**: POST /analyze

**Input**: Repository data with contributor metrics (commits, lines, files, timestamps)

**Process**:
1. Calculate feature engineering metrics (code_contrib, file_importance, temporal features)
2. Normalize contribution percentages across all contributors
3. Load trained models and scalers
4. Transform features using StandardScaler
5. Predict cluster and flag using Random Forest classifiers
6. Return predictions with confidence scores

**Output**: JSON with cluster, flag, confidence scores per contributor

### Node Fallback
If the FastAPI service is unreachable or returns an error, the Express server now defers to `greedyContributorSearch` (TypeScript mirror of the Python heuristic) and annotates responses with `source: "fallback"` plus an operator-facing message. Fallback predictions reuse the same heuristic weights described above and do not include ML confidence scores.

### Tunable Parameters
ML service behavior can be adjusted via training data and model retraining:
- Cluster thresholds learned from labeled examples
- Temporal pattern recognition from commit distribution data
- Feature importance weights automatically derived from Random Forest training

---

## 9. Frontend (React + Tailwind + shadcn/ui)
- Analyze card: repo input and "Fetch & Analyze" button
- Contributor Details: large grid cards, one per user (each metric on its own line for readability)
- Contribution Share pie: hides 0% slices
- Commit Timeline: multi-line (one per user) showing temporal distribution
- Cluster Classification tabs: All/Core/Moderate/Minor with ML confidence scores displayed
- Dark Mode: toggle in header; persists in localStorage and updates CSS variables.

Accessibility: semantic headings, color-contrast conscious theme, responsive layout.

---

## 10. Environment
- GITHUB_API_TOKEN — Personal access token (repo read scope)
- MONGO_URI — MongoDB Atlas connection string
- MONGO_DB_NAME — optional (default: contributiondb)
- ML_SERVICE_URL — FastAPI ML service endpoint (default: http://localhost:8000)

### Local Development (Windows PowerShell example)
1. `pnpm install`
2. `pnpm dev` (starts Vite + Express on http://localhost:8080)
3. In a second terminal:
   - `set ML_SERVICE_URL=http://localhost:8000`
   - `cd group-contribution-analyzer\ml-model`
   - `python -m venv .venv`
   - `.venv\Scripts\activate`
   - `pip install -r requirements.txt`
   - `uvicorn main:app --host 0.0.0.0 --port 8000`
4. Open http://localhost:8080 and run AI Contributor Search; UI badge shows whether ML or fallback answered.

---

## 11. Machine Learning Methodology

### 10.1 Supervised Learning Approach
Both cluster and flag predictions use supervised learning, where models learn from labeled historical data representing diverse contribution patterns across various project types and durations.

### 10.2 Model Selection
**Random Forest** was chosen for:
- High accuracy on tabular data
- Built-in feature importance analysis
- Resistance to overfitting with proper hyperparameters
- No complex preprocessing requirements
- Interpretable decision boundaries

### 10.3 Training Data Composition
194 training samples covering:
- Short projects (1-7 days) and long projects (1000+ days)
- Various contributor types: core developers, occasional contributors, last-minute submitters
- Different contribution sizes: from single commits to 200+ commits
- Diverse temporal patterns: steady work, sporadic activity, deadline rushes

### 10.4 Feature Engineering Rationale
**Cluster Model Features**: Focus on contribution volume and quality
- contribution_percentage: Primary indicator of relative impact
- lines_added/deleted: Code volume metrics
- file_importance: Quality weighting
- commits: Activity frequency

**Flag Model Features**: Focus on temporal patterns
- active_days: Consistency indicator
- commit_concentration_end: Deadline-rush detection
- project_duration: Context for activity distribution

### 10.5 Model Evaluation
- Training accuracy: 100% (both models)
- Feature importance extracted for interpretability
- Confidence scores provided for each prediction
- Fallback rules derived from feature importance insights

---

## 12. Rationale & Limitations
- LOC is imperfect; combined with file-importance and ML classification it's more robust than raw counts alone.
- Tests/config/docs still matter; they're weighted appropriately but not zeroed out.
- ML models trained on 194 samples; performance may vary on unusual contribution patterns not represented in training data.
- Time-based heuristics reduce gaming but cannot detect all cases; reviewers should still inspect outliers.
- Models can be retrained with additional labeled data to improve coverage of edge cases.

---

