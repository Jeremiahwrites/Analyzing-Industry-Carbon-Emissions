# 🌍 Analyzing Industry Carbon Emissions

![Carbon Emissions](pollution.jpg)

> *“More than 75% of global greenhouse gas emissions are linked to the products we consume.”*
> — Source: The Carbon Catalogue (Nature)

---

## 📌 Project Overview

This project explores **Product Carbon Footprints (PCFs)** across industries using publicly available data from *The Carbon Catalogue*.

A Product Carbon Footprint measures the **total greenhouse gas emissions (CO₂ equivalent)** generated throughout a product’s lifecycle — from raw material extraction to production, transportation, and disposal.

The goal of this analysis is to:

* Identify **which industries contribute the most emissions**
* Understand **company-level participation within industries**
* Highlight **carbon concentration patterns**
* Provide **data-driven sustainability insights**

---

## 🗂️ Dataset Description

The dataset is stored in a PostgreSQL table: `product_emissions`.

| Column                         | Description                               |
| ------------------------------ | ----------------------------------------- |
| `product_name`                 | Name of the product                       |
| `company`                      | Company producing the product             |
| `industry_group`               | Industry classification                   |
| `country`                      | Country of origin                         |
| `year`                         | Reporting year                            |
| `carbon_footprint_pcf`         | Product carbon footprint (CO₂ equivalent) |
| `weight_kg`                    | Product weight                            |
| `upstream_percent_total_pcf`   | Emissions from supply chain               |
| `operations_percent_total_pcf` | Emissions from production                 |
| `downstream_percent_total_pcf` | Emissions after production                |

---

## 🧠 Key Analysis Query

```sql
SELECT DISTINCT industry_group,
       COUNT (DISTINCT company) AS num_companies,
       ROUND(SUM (carbon_footprint_pcf), 1) AS total_industry_footprint
FROM product_emissions
WHERE year = 2017
GROUP BY industry_group
ORDER BY total_industry_footprint DESC;
```

---

## 📊 Results Summary (2017)

| Industry                           | Companies | Total Carbon Footprint |
| ---------------------------------- | --------- | ---------------------- |
| Materials                          | 3         | 107,129                |
| Capital Goods                      | 2         | 94,942.7               |
| Technology Hardware & Equipment    | 4         | 21,865.1               |
| Food, Beverage & Tobacco           | 1         | 3,161.5                |
| Commercial & Professional Services | 1         | 740.6                  |
| Software & Services                | 1         | 690                    |

---

## 🔍 Key Insights

### 1. 🏭 Heavy Industries Dominate Emissions

* **Materials** and **Capital Goods** industries contribute **~80%+ of total emissions**
* These sectors are inherently carbon-intensive due to:

  * Raw material extraction
  * Energy-heavy manufacturing processes

👉 *Implication:* Climate strategies must prioritize **industrial decarbonization**

---

### 2. ⚖️ Emissions Are Highly Concentrated

* Just **2 industries** dominate the emission landscape
* Meanwhile, **Software & Services** contributes **negligible emissions**

👉 *Insight:* Not all industries carry equal climate responsibility

---

### 3. 🧩 More Companies ≠ More Emissions

* **Technology Hardware & Equipment** has the **highest number of companies (4)**
* Yet ranks **3rd in emissions**

👉 *Conclusion:* Emissions are driven more by **industry type** than **company count**

---

### 4. 🍔 Consumer-Facing Industries Are Lower Than Expected

* **Food, Beverage & Tobacco** shows relatively low emissions in this dataset

👉 *Caution:* This may reflect:

* Limited dataset coverage
* Product-level reporting differences

---

### 5. 💻 Digital Economy Has a Smaller Footprint

* **Software & Services** contributes the least emissions

👉 *Opportunity:* Transitioning toward **digital-first solutions** may reduce global emissions

---

## 🌱 Strategic Implications

* **Policy Focus:** Regulate high-impact industries (Materials, Capital Goods)
* **Business Strategy:** Invest in cleaner production technologies
* **Consumers:** Understand hidden emissions behind everyday products
* **Innovation:** Accelerate low-carbon alternatives in manufacturing

---

## 🚀 Future Work

* Analyze **emission stages** (upstream vs downstream)
* Compare **year-over-year trends**
* Identify **top polluting companies**
* Build **interactive dashboards (Power BI / Tableau)**

---

## 🛠️ Tools Used

* PostgreSQL (SQL Analysis)
* Data sourced from *Nature – The Carbon Catalogue*
* GitHub for documentation

---

## 📢 Final Thought

> The biggest climate impact doesn’t come from what we see —
> it comes from how things are made.

Understanding industry-level emissions is the first step toward **building a sustainable future**.

