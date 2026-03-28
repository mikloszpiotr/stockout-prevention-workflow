# AI Workflow Example: Stockout Prevention & Replenishment Automation

##  Problem

Stockouts occur due to:

- Forecast errors
- Demand spikes
- Delayed replenishment decisions

**Business Impact**
- Lost sales
- Reduced service level
- Customer dissatisfaction

##  Objective

Build an automated workflow that:

- Detects stockout risk early
- Quantifies severity
- Recommends replenishment actions
- Generates decision-ready outputs

##  Workflow Architecture

`Demand Data → Risk Detection → AI Agent → Decision Logic → Action Output`

##  Step-by-Step Workflow

### 1. Data Ingestion

**Inputs**
- Forecast
- Current inventory
- Lead time
- Demand variability

**Python Example**
```python
import pandas as pd

df = pd.read_csv("demand_data.csv")
```

### 2. Stockout Risk Detection

**Logic**  
If projected inventory < 0 → risk

**Python Example**
```python
df['projected_inventory'] = df['inventory'] - df['forecast']
df['stockout_risk'] = (df['projected_inventory'] < 0).astype(int)
```

### 3. Risk Severity Scoring

**Purpose**  
Prioritize critical SKUs

**Python Example**
```python
df['risk_score'] = abs(df['projected_inventory']) * df['margin']
```

### 4. AI Agent Layer (Decision Support)

**Role**  
- Interpret risk
- Generate recommendations

**Python Example**
```python
def recommend_action(row):
    if row['stockout_risk'] == 1:
        return "Increase replenishment or expedite order"
    return "No action"

df['recommendation'] = df.apply(recommend_action, axis=1)
```

### 5. Replenishment Decision

**Core Formula**  
`Reorder quantity = Demand + Safety Stock – Inventory`

**Python Example**
```python
z = 1.65
df['safety_stock'] = z * df['std']
df['order_qty'] = df['forecast'] + df['safety_stock'] - df['inventory']
```

### 6. Prioritization Engine

**Goal**  
Focus on highest business impact

**Python Example**
```python
df = df.sort_values(by='risk_score', ascending=False)
```

### 7. Output Layer

**Outputs**
- Priority SKU list
- Recommended actions
- Order quantities

**Python Example**
```python
output = df[['sku', 'risk_score', 'recommendation', 'order_qty']]
```

##  Final Output (Decision Table)

| SKU | Risk Score | Recommendation       | Order Qty |
|-----|------------|---------------------|-----------|
| A   | 123        | High<br>Expedite shipment | 500       |
| B   | 456        | Medium<br>Increase order  | 200       |

##  Automation Opportunities

This workflow can be extended into:

-  Daily automated pipeline
-  Streamlit dashboard for planners
-  Alerts (email / Slack)
-  Integration with ERP systems

##  Business Impact

- Reduced stockouts
- Faster reaction to demand changes
- Standardized replenishment decisions
- Improved service level

##  Key Insight

**The value is not in detecting the problem.**

**The value is in:**
>  **Detect → Prioritize → Decide → Act**
