# Build a Voice of the Customer (VoC) Analysis App

## Purpose

Build a web application that analyzes B2B customer comments using the MODCO 8-dimension strategic framework. The app takes an Excel file of customer comments as input and produces sentiment analysis, strategic dimension mapping, thematic analysis, and customer segmentation with remediation plans. **No API keys or external services are required** -- all analysis uses local Python NLP libraries.

---

## Technology Stack

- **Language:** Python 3.9+
- **Web Framework:** Streamlit
- **Sentiment Analysis:** VADER (vaderSentiment library)
- **Dimension Mapping:** Keyword dictionary matching (regex, built-in Python)
- **Thematic Analysis:** TF-IDF (scikit-learn)
- **Customer Segmentation:** K-Means clustering (scikit-learn)
- **Charting:** Plotly
- **Data Handling:** pandas, openpyxl (for Excel files), numpy

### Required Packages

```
streamlit>=1.30.0
pandas>=2.0.0
openpyxl>=3.1.0
numpy>=1.24.0
vaderSentiment>=3.3.2
scikit-learn>=1.3.0
plotly>=5.18.0
```

No LLM API SDKs are needed. Everything runs locally.

---

## Domain Knowledge: The MODCO Framework

This app is built around the **Mittal and Sridhar (2020) B2B Customer Value Framework**, which defines 8 strategic dimensions that capture the full scope of a B2B company's customer relationship:

| Code | Dimension | What It Covers |
|------|-----------|----------------|
| **ISB** | Initial Sales & Bidding | Sales process, proposals, bidding, onboarding, sales representative knowledge |
| **PSQ** | Product/Service Quality | Product reliability, equipment condition, performance, workmanship |
| **PB** | Pricing & Billing | Invoice accuracy, pricing fairness, payment terms, damage charges, cost competitiveness |
| **OSS** | Ongoing Service & Support | Post-sale service, maintenance, technical support, troubleshooting, warranty |
| **COMM** | Communication | Responsiveness to inquiries, accessibility, single point of contact, follow-up frequency |
| **PM** | Project Management | Timeline adherence, coordination, on-time delivery, milestone management |
| **SA** | Safety | Safety practices, compliance, incident handling, safety culture, training |
| **SU** | Sustainability & Social Responsibility | Environmental practices, community engagement, ethical conduct, local content |

Each dimension can carry a **valence**:
- **Positive (_P):** Customer praises or expresses satisfaction about this dimension
- **Negative (_N):** Customer complains or expresses dissatisfaction about this dimension
- **Neutral (_NT):** Customer mentions this dimension factually without clear sentiment

A single comment can map to **multiple dimensions** with **different valences**. For example: *"The equipment quality is excellent but billing has been a nightmare"* maps to PSQ_P and PB_N.

---

## App Architecture

The app is a **single-file Streamlit application** with a **5-step linear pipeline**. Each step must complete before the next becomes available. All intermediate results are stored in session state to persist across Streamlit reruns.

### Session State Variables

| Variable | Type | Set By |
|----------|------|--------|
| `step_completed` | integer (0 through 5) | Each step on completion |
| `raw_comments` | DataFrame | Step 1 |
| `sentiment_results` | DataFrame | Step 2 |
| `dimension_results` | DataFrame | Step 3 |
| `thematic_results` | dictionary | Step 4 |
| `segmentation_results` | dictionary | Step 5 |

### Layout

- **Sidebar:** Step progress tracker showing completed/current/locked steps, and an "About" section explaining the NLP methods used
- **Main Area:** Renders one step at a time based on `step_completed` value
- **Page Config:** Wide layout

---

## Step 1: Upload Customer Comments

### What It Does
Accepts an Excel file (.xlsx) upload. Reads the first column (Column A), which contains free-text customer comments. Displays the raw data and summary statistics.

### Input Format
- Excel file with customer comments in Column A (first column)
- Header row required (any header text is fine; it gets renamed internally)
- All other columns are ignored
- Typical dataset: 100 rows of B2B customer feedback text

### Implementation Details
1. Use `st.file_uploader` accepting `.xlsx` files
2. Read with `pandas.read_excel(file, usecols=[0])` to extract only Column A
3. Rename the column to `"comment"`
4. Drop any rows where the comment is empty/null
5. Use 1-based row indexing for user-friendliness

### Display
- Scrollable data table of all comments
- Three metric cards: Total Comments, Average Length (characters), Longest Comment (characters)
- "Proceed to Step 2" button that stores the DataFrame and advances

---

## Step 2: Sentiment Analysis (VADER)

### What It Does
Applies the VADER (Valence Aware Dictionary and sEntiment Reasoner) lexicon-based sentiment analyzer to each comment. Classifies each comment as a Complaint, Compliment, or Neutral based on the compound sentiment score.

### Implementation Details
1. Initialize `SentimentIntensityAnalyzer()` from the vaderSentiment library
2. For each comment, call `polarity_scores()` which returns: `compound`, `pos`, `neg`, `neu` scores
3. Classification thresholds (VADER standard):
   - **Compliment:** compound score >= 0.05
   - **Complaint:** compound score <= -0.05
   - **Neutral:** compound score between -0.05 and 0.05
4. Store results as a DataFrame with columns: `comment`, `compound_score`, `positive`, `negative`, `neutral`, `classification`

### Display
- Three metric cards showing count and percentage of Complaints, Compliments, and Neutral
- **Pie chart** (Plotly) of sentiment distribution, color-coded: red for Complaints, green for Compliments, blue for Neutral
- Full scrollable table with all sentiment scores
- "Proceed to Step 3" button

---

## Step 3: Strategic Dimension Mapping (Keyword Dictionary)

### What It Does
Maps each comment to one or more of the 8 MODCO strategic dimensions using a curated keyword dictionary. The valence (Positive/Negative/Neutral) for each matched dimension is derived from the comment's VADER compound score from Step 2.

### Implementation Details

**Keyword Dictionary:** Each of the 8 dimensions has a list of 15-30 keyword phrases derived from the MODCO paper's Figure 3B descriptions. Here is the complete dictionary to use:

```
ISB: sales, salesperson, sales rep, sales representative, sales team, bid,
     bidding, proposal, quote, onboarding, initial, buying experience,
     new customer, new account, sign up, signed up, first order,
     first experience, contract negotiation, sales process, sales call, pitch

PSQ: quality, product, equipment, unit, units, container, containers,
     reliable, reliability, performance, workmanship, well-built, well built,
     durable, durability, condition, broken, break down, breakdown, defect,
     defective, malfunction, functionality, specifications, specs, good shape,
     bad shape, wear and tear, damage, damaged

PB:  price, pricing, cost, charge, charges, bill, billing, invoice, invoicing,
     payment, rate, rates, fee, fees, expensive, cheap, affordable, overcharge,
     overcharged, surcharge, competitive price, fair price, change order,
     additional charge, surprise charge, hidden charge, hidden fee, credit,
     refund, discount, insurance, certificate

OSS: service, support, maintenance, repair, repairs, troubleshoot,
     troubleshooting, warranty, fix, fixed, replacement, replace, technician,
     tech support, after-sale, after sale, post-sale, post sale, service call,
     service request, help desk, customer service, response time, turnaround,
     swap, swapped

COMM: communication, communicate, contact, reach, reachable, unreachable,
      responsive, responsiveness, unresponsive, follow up, follow-up, callback,
      call back, phone call, email, voicemail, answer, answered, return call,
      point of contact, account manager, accessibility, transparent,
      transparency, inform, informed, update, notification, notify, attention

PM:  delivery, deliver, delivered, on time, on-time, late, delay, delayed,
     schedule, scheduling, timeline, coordination, coordinate, project,
     project management, planning, milestone, deadline, pickup, pick up,
     pick-up, drop off, drop-off, logistics, dispatch, dispatched, timely

SA:  safety, safe, unsafe, hazard, hazardous, accident, injury, injured,
     incident, compliance, osha, regulation, protective, ppe, training,
     certified, certification, inspection, security, risk

SU:  environment, environmental, sustainability, sustainable, green, carbon,
     emission, emissions, recycle, recycling, waste, community,
     social responsibility, csr, ethical, ethics, local, diversity, inclusion,
     renewable, eco-friendly, eco friendly
```

**Matching Rules:**
- Case-insensitive matching
- For short keywords (4 characters or fewer), use word boundary regex matching (`\bword\b`) to avoid false positives (e.g., "rate" should not match inside "celebrate")
- For longer keywords (5+ characters), use simple substring matching
- A comment can match multiple dimensions
- If no dimension matches, default to OSS (Ongoing Service & Support) since generic feedback like "good job" typically relates to overall service experience

**Valence Assignment:**
- Use the comment's VADER compound score from Step 2
- compound >= 0.05 means Positive valence for all matched dimensions
- compound <= -0.05 means Negative valence
- Otherwise Neutral

**Output:** DataFrame with columns: `comment`, `dimension_codes` (list of strings like `["PB_N", "COMM_N"]`), `dimension_details` (list of dicts with code, valence, and keywords_matched)

### Display
- **Horizontal bar chart** (Plotly) showing frequency of each dimension across all comments, sorted by count
- **Heatmap** (Plotly) showing dimension-by-valence cross-tabulation (rows = 8 dimensions, columns = Positive/Neutral/Negative, cells = count)
- Full scrollable table of comments with their assigned dimension codes
- "Proceed to Step 4" button

---

## Step 4: Thematic Analysis (TF-IDF)

### What It Does
For each strategic dimension that has comments mapped to it, uses TF-IDF (Term Frequency-Inverse Document Frequency) to identify the most distinctive terms, then groups co-occurring terms into emergent sub-themes.

### Implementation Details

1. **Group comments by dimension:** From Step 3 results, collect all comments assigned to each dimension code (a comment can appear in multiple dimension groups)
2. **One TF-IDF analysis per dimension:**

**TF-IDF Configuration:**
```python
TfidfVectorizer(
    max_features=30,        # top 30 candidate terms
    stop_words=<custom list>,  # extended English stop words plus domain-generic words
    ngram_range=(1, 2),     # unigrams and bigrams
    min_df=1,               # include terms appearing in at least 1 document
    max_df=0.95,            # exclude terms appearing in >95% of documents
)
```

**Theme Extraction Algorithm:**
1. Compute mean TF-IDF score per term across all comments in the dimension
2. Rank terms by mean TF-IDF score; take top 15
3. Build a term-to-comment mapping (which comments contain each term)
4. Greedy clustering: for each top term not yet assigned to a theme, start a new cluster. Add other unassigned terms if they co-occur in at least 30% of the same comments
5. Name each theme by joining the top 2-3 terms in the cluster
6. For each theme: select 2-3 representative quotes from the clustered comments, compute average VADER sentiment to determine tendency (Positive/Negative/Mixed)
7. Generate operational implications text noting the theme frequency, sentiment, and key terms
8. Cap at 6 themes per dimension; collect remaining comments under "Other / General"

**Output:** Dictionary keyed by dimension code. Each value contains: `dimension`, `dimension_name`, `total_comments_analyzed`, `themes` (array of theme objects with `theme_name`, `frequency`, `representative_quotes`, `sentiment_tendency`, `operational_implications`)

### Display
- One **expandable section** per dimension, labeled with dimension name, number of themes found, and total comments analyzed
- Inside each expander, for each theme:
  - Theme name (bold), frequency count, sentiment tendency (color-coded: green for Positive, red for Negative, orange for Mixed)
  - Representative quotes displayed in info callout boxes
  - Operational implications in a caption
  - Divider between themes
- "Proceed to Step 5" button

---

## Step 5: Customer Segmentation & Remediation (K-Means)

### What It Does
Builds a feature vector per customer from their sentiment score and dimension-valence indicators, then uses k-means clustering to group customers into segments. Each segment gets an auto-generated profile and a MODCO-contextualized remediation plan.

### Implementation Details

**Feature Matrix Construction (per customer):**
- 1 feature: `compound_score` (VADER sentiment from Step 2)
- 24 binary features: one for each dimension-valence combination (8 dimensions x 3 valences = `ISB_P`, `ISB_N`, `ISB_NT`, `PSQ_P`, ..., `SU_NT`). Value is 1 if the comment was assigned that code in Step 3, 0 otherwise.
- Total: 25 features per customer

**Clustering Pipeline:**
1. Standardize all features with `StandardScaler` (zero mean, unit variance)
2. Run k-means for k=2 through k=min(6, n-1) and record Within-Cluster Sum of Squares (WSS) for elbow plot
3. Fit final k-means with user-selected k (default 3, adjustable via slider from 2-5)
4. Assign cluster labels

**Segment Profiling (per cluster):**
- Count total customers in the cluster
- Compute dominant dimensions (sum the binary dimension indicators)
- Determine dominant sentiment from the classification counts (Complaint/Compliment/Neutral)
- Auto-generate a descriptive segment name: `"{Sentiment} -- {Top 2 Dimensions}"`
- Auto-generate a description with customer count, complaint/compliment percentages, and focal dimensions
- Select first 3 customers as representative comment rows

**Remediation Plans:**
Use a predefined template of MODCO-contextualized B2B actions per dimension:

```
ISB: Streamline proposal-to-contract process | Train sales reps on site needs | CRM bid follow-up tracking
PSQ: Quarterly equipment condition audits | Product quality feedback loop | Predictive maintenance schedules
PB:  Billing audit for invoice-quote mismatches | Automated invoice generation | Transparent damage charge schedule
OSS: Service response SLA (48-hour guarantee) | Dedicated service hotline | Post-service satisfaction follow-up
COMM: Dedicated account managers for multi-site | Proactive check-in cadence | Customer communication portal
PM:  Project management dashboards | Delivery commitment tracking | Quarterly business reviews
SA:  Monthly safety compliance reporting | Safety incident communication protocol | Annual safety certification
SU:  Annual sustainability report | Waste reduction tracking | Local community partnerships
```

For each segment, pull remediation actions from the templates matching the segment's top dimensions. Add timeline and success metrics based on sentiment (negative segments get urgent timelines; positive segments get reinforcement timelines).

**Cross-Tabulation:** Check which themes from Step 4 appear across multiple segments.

**Executive Summary:** Auto-generated text noting the number of segments, how many are negative, and the most common dimensions overall.

### Display
- **Executive Summary** in a success callout box
- **Elbow Plot** (Plotly line chart) showing WSS vs k for cluster quality assessment
- One **expandable section** per segment (expanded by default), showing:
  - Segment name and size in the header
  - Description, dominant sentiment, key dimensions, representative comment row numbers
  - **Remediation Plan** subsection with: bulleted priority actions, timeline, expected impact, success metrics
- **Cross-Tabulation Summary** section

---

## Running the App

```bash
pip install -r requirements.txt
streamlit run app.py
```

Then:
1. Upload an Excel file with customer comments in Column A
2. Walk through all 5 steps sequentially
3. No API key or external service needed

---

## Quick Reference: Data Flow

```
Excel Upload (Column A)
    |
    v
Step 1: raw_comments DataFrame [comment]
    |
    v
Step 2: sentiment_results DataFrame [comment, compound_score, classification]
    |
    v
Step 3: dimension_results DataFrame [comment, dimension_codes, dimension_details]
    |          (uses keyword dictionary + VADER compound score for valence)
    v
Step 4: thematic_results Dict {dim_code -> {themes: [...]}}
    |          (uses TF-IDF + greedy term clustering)
    v
Step 5: segmentation_results Dict {segments: [...], cross_tabulation_summary, executive_summary}
               (uses k-means on 25-feature matrix + predefined remediation templates)
```

Each step reads from the previous step's session state output and writes its own results to session state. All computation happens locally in the browser session -- no external API calls.
