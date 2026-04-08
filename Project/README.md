# Delivery Route Optimization using Machine Learning

## 1. Business Context

Efficient delivery routing is critical in logistics, where delays increase operational costs and impact customer satisfaction.

---

## 2. Objective

To predict delivery travel time and optimize route distances to reduce total delivery time and cost.

---

## 3. Dataset

- ~144,000 delivery records
- Features include:
  - Actual distance to destination
  - Travel time
  - OSRM estimated time/distance
- Data cleaned to remove invalid entries and outliers

---

## 4. Approach

### Predictive Modeling
- Built regression models:
  - Linear Regression (R² ≈ 0.96)
  - Random Forest (R² ≈ 0.964)

### Optimization
- Formulated objective function to minimize:
  - Travel time
  - Fuel cost
- Applied constrained optimization using SciPy

---

## 5. Results

- Achieved ~15% reduction in average delivery time  
- Improved efficiency by balancing speed and cost factors  

---

## 6. Key Insight

Combining predictive modeling with optimization provides more actionable value than prediction alone.

---

## 7. Limitations

- Assumes constant average speed  
- Does not account for real-time traffic or delivery constraints  

---

## 8. Project Assets

- 📄 Report: `reports/delivery-route-optimization.pdf`  
- 📓 Notebook: `notebooks/route_optimization.ipynb`  

---

## 9. Tools

- Python (Pandas, NumPy)
- Scikit-learn
- SciPy (Optimization)
- Seaborn, Matplotlib