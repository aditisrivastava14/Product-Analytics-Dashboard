# 📊 Product Analytics & PMF Dashboard – E-commerce Startup

## Project Overview
This project simulates a real-world **product analytics and strategy engagement** for an early-stage e-commerce startup.  
The goal was to go beyond basic dashboards and answer founder-level questions such as:

- Where are users dropping in the funnel?
- How long does it take users to experience value?
- What differentiates high-quality users from low-quality users?
- What product improvements could accelerate growth?

The analysis focuses on **user behavior, conversion friction, and product-market fit signals** rather than just surface-level metrics.



## Dataset
Event-level dataset representing user interactions with a product.

Each row = one user action.

Key fields include:
- `user_id`
- `event_type` (visit, view, add_to_cart, checkout, purchase)
- `event_datetime`
- `device`, `traffic_source`
- `days_to_purchase`
- `events_before_purchase`
- `segment` (Fast, Medium, Slow)

Scale:
- 320,000+ events  
- 12,000 users  



## Key Analyses Performed

### 1. Funnel Analysis
Built a user-level funnel:
visit → view → add_to_cart → checkout → purchase

Identified where friction exists in the journey and how users progress across stages.



### 2. Time-to-Value (Time to Purchase)
Calculated the number of days between first interaction and first purchase.

Key findings:
- Average time to purchase: ~108 days  
- Fast users convert within ~30 days  
- Slow users take 150–300+ days  

This revealed that value is not communicated consistently early in the experience.



### 3. Behavioral Segmentation
Users were segmented into:
- **Fast converters**
- **Medium converters**
- **Slow converters**

Based on how quickly they converted.



### 4. Behavioral Insight (Core Finding)
Compared effort before purchase:

| Segment | Avg Events Before Purchase |
|--------|-----------------------------|
| Fast | ~3 |
| Medium | ~8 |
| Slow | ~17 |

This shows that:
> High-quality users experience value quickly,  
> while low-quality users struggle through prolonged browsing loops.



### 5. Early Behavior Analysis
Analyzed first 5 events per user and found:
- Fast users reach purchase much earlier in their journey  
- Slow users remain stuck in visit/view behavior  
- Strong evidence of missing guidance toward activation



## Strategic Recommendations
Based on the analysis, realistic product recommendations include:

- Improve early activation (encourage add-to-cart earlier)
- Reduce friction between view → add_to_cart  
- Add behavioral nudges for users stuck in browsing loops  
- Design onboarding to guide users toward value faster  
- Use early behavior as a predictor of user quality  

This connects **data → product decisions → business outcomes**.



## Dashboard
A 4-sheet Tableau dashboard was built focusing on:
- User Funnel  
- Time to Purchase Distribution  
- Effort Before Conversion  
- Behavior by User Segment  

👉 Tableau Public Dashboard:  
**[(https://drive.google.com/file/d/1K3Dhix5dGM9zeiTALgMNZvb5mAxmocuD/view?usp=sharing)]**



## Tools Used
- Python (Pandas, NumPy)
- Jupyter Notebook
- Tableau
- Data Visualization
- Behavioral Analytics



## Why this project is different
This is not a simple visualization project.  
It demonstrates:
- Product thinking  
- Funnel & retention mindset  
- Behavioral segmentation  
- Strategic insight generation  
- Founder-focused analytics  

Equivalent to a real analytics engagement for a startup.



## Author
Aditi  

