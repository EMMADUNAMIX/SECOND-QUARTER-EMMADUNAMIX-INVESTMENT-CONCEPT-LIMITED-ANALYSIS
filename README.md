  # 🚛 Truck Maintenance Analysis (Q2: April – June)

## 📊 Project Overview
This analysis examines truck maintenance activities and costs for a haulage and logistics company during the second quarter (April–June).

The goal is to:
- Understand total maintenance spending
- Identify cost drivers (mechanics, trucks, items)
- Detect inefficiencies and repeated expenses
- Support decision-making on truck repairs and replacements


## 🧾 Dataset Summary
- **Total Records:** 12,363
- **Time Period:** April – June (Q2)
- **Key Fields:**
  - Date of transaction
  - Mechanic
  - Truck number
  - Driver
  - Item purchased
  - Quantity and cost

## 🧹 Data Preparation
The dataset was cleaned and standardized:
- Converted date column to proper datetime format
- Cleaned numeric fields (Amount, Rate, Quantity)
- Removed invalid and missing values
- Standardized text fields (drivers, mechanics, items)


## 💰 Total Maintenance Spend
The company spent a significant amount on truck maintenance during Q2.

### 🔍 Insight:
- Maintenance is a major operational cost driver
- Requires continuous monitoring and optimization

## 🧑‍🔧 Mechanic Cost Analysis
Top mechanics were identified based on total maintenance cost handled.

### 🔍 Insight:
- A small number of mechanics account for a large portion of total spend
- Could indicate:
  - Specialized repair roles
  - Or potential over-dependence

## 🚛 Truck Maintenance Cost Analysis
Trucks were ranked based on total maintenance cost.

### 🔍 Insight:
- Some trucks consistently incur high maintenance costs
- These trucks may:
  - Be aging or inefficient
  - Require frequent repairs

### ⚠️ Business Implication:
High-cost trucks should be evaluated for:
- Continued maintenance vs replacement
- Operational efficiency

## 📆 Quarterly Spend per Truck
Maintenance costs were analyzed per truck across Q2.

### 🔍 Insight:
- Some trucks show **increasing cost trends**
- Others have **consistent recurring expenses**

### 💡 Recommendation:
- Monitor cost trends per truck
- Flag trucks with rising maintenance costs


## 🛠️ Top Items Purchased
Frequently purchased and high-cost items were identified.

### 🔍 Insight:
- Certain items are repeatedly purchased across trucks
- Indicates:
  - Common mechanical failures
  - Potential bulk purchasing opportunities

## 👨‍✈️ Driver Purchase Behavior
Analysis of driver-related purchases revealed repeated buying patterns.

### 🔍 Insight:
- Some drivers repeatedly purchase the same items
- Possible reasons:
  - Poor driving habits
  - Truck-specific mechanical issues
  - Lack of monitoring

## 🔁 Repeated Item Purchases (Critical Finding)
Repeated purchases of the same items for the same trucks and drivers were identified.

### 🔍 Insight:
- Strong indicator of:
  - Recurring mechanical faults
  - Inefficient repairs
  - Potential misuse or lack of oversight

## 🚨 Key Findings
- Maintenance costs are concentrated among a few trucks and mechanics
- Some trucks are significantly more expensive to maintain
- Repeated item purchases suggest unresolved mechanical issues
- Driver-related patterns may contribute to increased costs

## 📌 Recommendations
- Implement **preventive maintenance schedules**
- Track **cost per truck over time**
- Investigate trucks with **frequent repeated repairs**
- Introduce **approval controls for high-cost transactions**
- Monitor **driver and mechanic activity**
- Consider **scrapping or replacing high-cost trucks**


## 🧠 Conclusion
This analysis highlights that maintenance cost is not just about total spending, but about **efficiency, patterns, and decision-making**.

By addressing recurring issues and optimizing maintenance strategies, the company can significantly reduce operational costs and improve fleet performance.
