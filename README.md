# ai-personalization-retention-analysis
AI-driven personalization impact on engagement and retention
# 🎬 AI-Driven Personalization & User Retention Analysis

## 📌 Project Overview
Streaming platforms invest heavily in AI-driven personalization to improve user engagement and reduce churn. This project analyzes how personalization influences user engagement and retention by examining behavioral interaction data and simulating personalized versus non-personalized experiences. The goal is to derive **actionable product insights**, not to optimize algorithmic accuracy.

---

## ❓ Problem Statement
While personalization is widely adopted in streaming platforms, its direct impact on user retention is not always clearly quantified.

This project asks:

**Does AI-driven personalization meaningfully improve user engagement and retention, and should streaming platforms continue investing in it?**

---

## 📊 Dataset & Assumptions
- **Dataset:** MovieLens (public user–movie interaction dataset)
- **Data Used:**
  - User IDs
  - Movie IDs
  - Ratings (used as an engagement proxy)
  - Timestamps (used for behavioral activity analysis)
  - Genres (used to simulate personalization)

### Key Assumptions
- Ratings and interaction frequency are proxies for user engagement.
- Retention is defined behaviorally (continued interaction over time), not by subscription cancellation.
- Personalization exposure is approximated using **content focus (genre diversity)** due to lack of direct recommendation logs.

---

## 🧠 Methodology (High-Level)

### 1. Engagement Definition
User engagement was measured using:
- **Interaction frequency** (number of content interactions)
- **Engagement intensity** (average rating)

Users were segmented into **Low, Medium, and High engagement** groups using quantile-based thresholds.

---

### 2. Retention Logic
To avoid end-of-dataset bias, retention was defined using **user activity span**:
- Users with sustained interaction over time were labeled **Retained**
- Users with minimal activity duration were labeled **Churn-risk**

---

### 3. Engagement → Retention Analysis
Retention rates were compared across engagement segments to evaluate whether higher engagement correlates with improved retention.

---

### 4. Personalization Simulation
Personalization effects were simulated using **genre diversity**:
- Fewer unique genres → higher personalization exposure
- More unique genres → lower personalization exposure

Users were segmented into **High, Medium, and Low personalization** groups.

---

### 5. A/B-Style Framing
- **Control group:** Low personalization exposure
- **Treatment group:** High personalization exposure

Engagement and retention outcomes were compared across these groups.

---

## 📈 Key Insights
- **Strong engagement–retention relationship:**  
  High-engagement users were over **6× more likely to be retained** than low-engagement users.
  
- **Personalization increases engagement:**  
  Users with higher personalization exposure were significantly more likely to fall into higher engagement segments.
  
- **Personalization improves retention:**  
  High-personalization users showed substantially higher retention rates compared to low-personalization users.

These findings suggest that **personalization indirectly reduces churn by driving sustained user engagement**.

---

## 💡 Business Recommendations
- Continue investing in AI-driven personalization as a retention lever.
- Focus personalization strategies on increasing **meaningful, sustained engagement**, not just short-term clicks.
- Balance personalization with content discovery to avoid over-filtering user experiences.
- Evaluate personalization success using engagement quality metrics, not volume alone.

---

## ⚠️ Limitations & Future Work
- Retention is behaviorally inferred and does not represent actual subscription cancellations.
- Personalization exposure is simulated using genre focus rather than real recommendation logs.
- Future work could include:
  - True A/B testing data
  - Session-level watch time
  - Cold-start personalization analysis
  - Ethical considerations such as filter bubbles and content diversity

---

## 🛠️ Tools & Technologies
- Python (pandas, matplotlib)
- Google Colab
- Public MovieLens dataset

---

## 🎯 Why This Project Matters
This project demonstrates how analytics and AI can be applied **thoughtfully** to inform product decisions, emphasizing business impact, interpretability, and user behavior rather than model complexity.
