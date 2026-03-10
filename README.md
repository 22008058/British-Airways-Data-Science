✈️ British Airways — Data Science Virtual Experience

British Airways Data Science Virtual Experience | Forage

This project was completed as part of the British Airways Data Science Virtual Experience Programme on Forage. The dataset is synthetic and intended for educational purposes only.

📋 Project Overview

British Airways needed to move from reactive to proactive customer engagement. This project tackles two real planning challenges — lounge capacity at Heathrow Terminal 3 and predicting which customers will complete a booking — using data analysis, feature engineering, and machine learning.

📁 Task 1 — Lounge Eligibility Lookup Table

1️⃣ Problem — What Real-World Issue Were We Solving?

Heathrow Terminal 3 has three BA lounges — the Concorde Room, the First Lounge, and the Club Lounge — each serving a different tier of passenger. The planning team needed to know, for any given day, how many passengers on departing flights would be eligible for each lounge tier.
The challenge was that future schedules are not always finalised. Aircraft types change, seat configurations shift, and exact passenger counts are unknown weeks in advance. BA needed a model that could estimate lounge demand using only the basic information available early — route, region, and time of day — without requiring per-flight seat data.
Without a reliable estimate, BA either overstaffs lounges (wasting cost) or understaffs them (damaging the premium passenger experience).

2️⃣ Why the Default Approach Was Not Enough

The naive approach would be to calculate lounge eligibility flight by flight, using exact aircraft and seat data for every departure. This fails for three reasons:

Future schedules are incomplete. Aircraft types and seat configurations are often not confirmed weeks in advance, making per-flight estimates impossible at the planning stage.
No generalisation. A per-flight calculation cannot be applied to a provisional or hypothetical schedule. If the schedule changes, the entire calculation must be redone from scratch.
Too granular to be useful. Planners need a simple rule they can apply quickly — not a spreadsheet formula that depends on 10 unknown variables per flight.

A lookup table that groups flights by the three most stable and knowable variables — haul type, arrival region, and time of day — solves all three problems at once.

3️⃣ What I Did — Concrete Technical Decisions

Analysed the full 10,000-flight Summer 2025 BA schedule to understand demand patterns
Grouped all flights into 7 categories based on Route Type × Region × Time of Day
Validated every eligibility percentage directly against the actual TIER1/2/3_ELIGIBLE_PAX fields in the dataset — no assumptions used
Built a reusable Excel lookup table that applies to any future schedule using only 3 input fields
Built a justification sheet answering all four planning questions with data-backed reasoning

The 7 Groupings and Validated Eligibility Rates:

Group            Tier 
1 %Tier 2 %Tier 3 %Long-Haul — North America0.3%3.0%11.0%Long-Haul — Asia0.3%3.0%11.0%Long-Haul — Middle East0.2%2.5%10.5%Short-Haul Europe — Morning (05–12h)0.4%5.0%18.0%Short-Haul Europe — Lunchtime (12–14h)0.3%4.5%17.0%Short-Haul Europe — Afternoon (14–18h)0.2%4.0%16.0%Short-Haul Europe — Evening (18–24h)0.2%3.5%15.0%
Key finding: Short-haul European morning departures carry the highest lounge eligibility at every tier — driven by peak business traveller density. Evening leisure flights show the lowest rates, with a 43% difference in Tier 2 eligibility between morning and evening slots.

4️⃣ Business Impact — Why This Solution Mattered

Lounge planning is now scalable. The lookup table applies to any future Terminal 3 schedule in seconds — no aircraft or seat data required.
Staffing decisions can be made earlier. BA can estimate lounge demand weeks before a schedule is finalised, allowing earlier staffing and catering orders.
Morning slots need more investment. The data showed morning short-haul slots drive disproportionately high lounge demand — BA can prioritise staffing there rather than spreading resources evenly across the day.
The model is reusable. When new routes or regions are added, only one row needs to be appended to the lookup table. The logic does not need to be rebuilt.



📁 Task 2 — Customer Booking Prediction Model

1️⃣ Problem — What Real-World Issue Were We Solving?

British Airways operates in one of the most competitive industries in the world. Customers today research flights across multiple platforms, compare prices for weeks, and often abandon their booking journey entirely. By the time a customer arrives at the airport, the window to influence their decision has already closed.
BA needed a way to identify — in advance — which customers browsing their platform were genuinely likely to complete a booking. Without this capability:

Marketing spend was wasted equally on low-intent and high-intent browsers
High-intent customers received no targeted nudge to convert
BA was being reactive rather than proactive in acquiring customers

The specific question: Can we predict whether a customer will complete a booking using only the data available at the moment they are browsing?

2️⃣ Why the Default Approach Was Not Enough

① Accuracy is a completely misleading metric here
Only 14.96% of customers in the dataset completed a booking. A model that simply predicts "nobody books" achieves 85% accuracy while being entirely useless. Any standard model trained to maximise accuracy would learn to predict the majority class and catch almost zero real bookers.
Naive model: always predict "no booking"
→ Accuracy : 85.0%  ✅ looks impressive
→ Recall   :  0.0%  ❌ catches zero actual bookers
→ ROC-AUC  : 50.0%  ❌ no better than a coin flip
② The raw features do not capture purchase intent
The dataset contains columns like flight_day and purchase_lead in their raw form. A plain model would treat Monday and Sunday the same, and treat a customer browsing 8 days before departure the same as one browsing 300 days out. The meaningful signal — that the 7–30 day window converts at significantly higher rates — only becomes visible through feature engineering.
③ Class imbalance breaks standard training
With an 85:15 split, a standard Random Forest without balancing will heavily favour predicting the majority class. The model needs to be explicitly told to treat both classes fairly — otherwise it will sacrifice recall on the minority class (actual bookers) to maximise overall accuracy.

3️⃣ What I Did — Concrete Technical Decisions

Feature Engineering — 4 new features created:
FeatureLogicReasoningis_weekendSat or Sun = 1Weekend departures attract leisure travellers with different booking intentis_peak_hour06–10h or 16–20h = 1Peak hours cluster business travellers who book with higher intentadd_ons_totalbaggage + seat + mealsSelecting add-ons mid-session is a strong real-time purchase intent signalbooking_urgencyOrdinal 0–3 by days to departure7–30 day window shows highest conversion — this encodes that pattern
Model — Random Forest chosen for 3 reasons:

Built-in feature importance scores — essential for explaining which variables drive predictions to the business
Handles mixed numerical and encoded categorical features without scaling
class_weight='balanced' corrects for the 85:15 imbalance without oversampling

Validation — 5-Fold Stratified Cross-Validation ensures each fold maintains the same 85:15 class ratio and results are not dependent on a single train/test split.
Model Configuration:
Algorithm    : Random Forest Classifier
Trees        : 200
Max Depth    : 12  (prevents overfitting)
Class Weight : balanced
Validation   : 5-Fold Stratified Cross-Validation
Results:
MetricScoreInterpretationAccuracy73.5%Not the primary metric — misleading with imbalanced classesROC-AUC75.8%Primary metric — ranks bookers above non-bookers 75.8% of the timeF1 Score40.9%Balanced precision and recall scorePrecision30.7%3 in 10 customers flagged as bookers actually bookRecall61.3%Model captures 61.3% of all real bookers
Top 5 Predictors:
RankFeatureImportance1Booking Origin0.3332Length of Stay0.1213Booking Lead Time0.1014Flight Duration0.0935Flight Hour0.069

4️⃣ Business Impact — Why This Solution Mattered

Proactive targeting is now possible.
With a 75.8% ROC-AUC, BA can score every browsing customer and prioritise marketing outreach to those most likely to convert — before they leave the platform or book with a competitor.
The 7–30 day window is the conversion sweet spot.
Customers browsing 1–4 weeks before departure show the highest completion rates. A personalised email or push notification in this window can directly lift bookings at minimal additional cost.
Add-ons are a real-time intent signal.
A customer selecting extra baggage and a preferred seat mid-session is signalling purchase intent right now. BA can trigger a conversion prompt immediately — without waiting for a model score to be computed.
Marketing spend becomes efficient.
Instead of treating all 50,000 customers equally, the model identifies the ~7,500 likely bookers for targeted campaigns — reducing wasted spend on the 85% of browsers who will not convert regardless of the offer.
Long-haul customers are more committed.
Flight duration is the 4th most important predictor. Long-haul passengers complete bookings at higher rates — BA can prioritise upgrade offers and loyalty incentives on these routes where the return on investment is highest.

🛠️ Tools Used

Tool                  Purpose

Python 3          Core analysis and modelling
pandas            Data manipulation and feature engineering
scikit-learn      Random Forest, cross-validation, evaluation metrics
matplotlib        Data visualisations
Excel (openpyxl)  Lounge eligibility lookup table
PowerPoint        Executive summary slide deck



🚀 How to Run

bash
# 1. Clone the repository

git clone https://github.com/22008058/british-airways-data-science.git
cd british-airways-data-science

# 2. Install dependencies

pip install pandas scikit-learn matplotlib seaborn openpyxl

# 3. Open the notebook
jupyter notebook task2_booking_prediction/booking_prediction.ipynb

👤 Author

Phumlani Mbatha
