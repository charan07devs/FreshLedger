# FreshLedger
Every wasted batch is a decision made too late.
https://fresh-flow-ai-4ecbadfc.base44.app
```
# 🚀 Expiry-to-Profit: DeadStock Rescue Engine

&gt; **Project Title:** Expiry-to-Profit: DeadStock Rescue Engine  
&gt; **Challenge:** Campus &amp; Industries | Build Smarter Ecosystems  
&gt; **Chosen Vertical:** Industries — Business Growth, Inventory Management &amp; Business Analytics  
&gt; **Target Audience:** Micro-retailers, local bakeries, pharmacies, and neighborhood kirana stores  
&gt; **Repository Rules:** Public GitHub Repository | Strictly 1 Branch (`main`) | Size &lt; 10 MB  

---

## 📌 Executive Summary &amp; Problem Statement

Local micro-retailers (bakeries, pharmacies, and neighborhood kirana stores) face severe profit margin erosion due to unmanaged inventory spoilage. Store owners typically guess discounts blindly when products are about to expire, leading to reactive inventory waste and lost revenue.

The **DeadStock Rescue Engine** turns expiring stock into instant cash-recovering flash sales. By scoring inventory batches by **Spoilage Risk**, recommending automated dynamic markdowns, generating high-margin **Anchor Combo Bundles**, and enabling 1-click **WhatsApp Flash-Sale Broadcast Cards**, the application empowers small business owners to minimize waste and optimize inventory turnover.

---

## 🛠️ The 6 Core Modules

1. **Inventory Management Module:** Master inventory tracking product catalog, batch IDs, costs, selling prices, expiration dates, and sales velocity.
2. **Spoilage Risk Detection Engine:** Predictive analytics engine scoring every stock batch by financial urgency and remaining shelf life.
3. **Smart Discount Recommendation Engine:** Dynamic pricing engine recommending time-sensitive markdowns (15%, 35%, 50%+).
4. **Smart Combo / Bundle Generator ("Anchor Strategy"):** Automated engine pairing slow-moving expiring items with fast-moving bestseller products to guarantee positive net margins.
5. **WhatsApp Flash Sale Generator:** Marketing tool generating formatted promotional cards with native WhatsApp deep links (`wa.me`) for instant broadcast.
6. **Profit Saved vs. Waste Loss Calculator:** Executive dashboard visualizing cumulative recovered revenue against unrecoverable stock loss.

---

## 🔄 End-to-End Workflow

```

[Page 2: Inventory Ingestion] │ ▼ [Page 3: Spoilage Risk Detection Engine] │ ▼ [Page 4: Decision Engine (Dynamic Discounts &amp; Anchor Combos)] │ ▼ [Page 5: WhatsApp Marketing &amp; Flash Sale Broadcast] │ ▼ [Page 1 &amp; 6: Executive Dashboard &amp; Business Analytics]

```

---

## 📊 Application Architecture &amp; 6-Page Navigation

* **Page 1: Executive Dashboard (Landing View)**
  * **Login ID &amp; Rating:** `RESCUE-ENG-2026` | ⭐⭐⭐⭐⭐ (5/5 High Impact)
  * **Top KPI Cards:** Total Items Managed, Units at Risk, Value at Risk (₹), Cumulative Profit Saved (₹).
  * **Hero CTA Button:** "Rescue Expiring Stock" (auto-filters items expiring in $\le 2$ days).
  * Urgent Spoilage Feed (top 3 critical items).
* **Page 2: Inventory Management (Master Table)**
  * Interactive table with 9 columns: `Product`, `Batch ID`, `Qty`, `Expires In (Days)`, `Velocity (Units/Day)`, `Sellout Prob. (%)`, `Units at Risk`, `Value at Risk (₹)`, and `Action` (**"Rescue Item"**).
* **Page 3: Spoilage Risk Analysis**
  * Risk Heatmap (Red $\le 2$ days, Yellow $3-7$ days, Green $&gt; 7$ days).
  * Decay Curve Visualizer depicting financial loss over time.
* **Page 4: Smart Offers &amp; Bundle Generator**
  * Dynamic Discount Cards (15%, 35%, 50%+ markdowns).
  * Anchor Pairing Visualizer (Slow expiring item + Fast bestseller).
* **Page 5: Marketing &amp; WhatsApp Flash-Sale Hub**
  * Live Message Template Box.
  * 1-Click WhatsApp Broadcast Button (`https://wa.me/?text=...`).
* **Page 6: Reports &amp; Business Analytics**
  * Comparative Bar Chart: **Profit Saved vs. Waste Loss**.
  * Rescued Inventory Breakdown by Category (Bakery, Dairy, Staples, Pharmacy).

---

## 🧮 Mathematical Algorithms &amp; Calculations

### 1. Spoilage Risk Score (SRS)
$$\text{SRS} = \frac{\text{Quantity } (Q) \times \text{Unit Cost } (C)}{\max(\text{Days to Expiry } (D), 0.5) \times \text{Sales Velocity } (V)}$$

### 2. Sellout Probability ($P_{\text{sell}}$)
$$P_{\text{sell}} = \min\left(1.0, \frac{V \times D}{Q}\right)$$

### 3. Units at Risk ($U_{\text{risk}}$) &amp; Value at Risk ($V_{\text{risk}}$)
$$U_{\text{risk}} = \max\left(0, Q - (V \times D)\right)$$
$$V_{\text{risk}} = U_{\text{risk}} \times \text{Unit Cost } (C)$$

### 4. Dynamic Discount Decision Logic
* **If $D &gt; 3$ days:** Recommend **15% Discount**.
* **If $D = 2$ days:** Recommend **35% Discount** OR trigger **Anchor Combo Bundle**.
* **If $D \le 1$ day:** Recommend **50%–70% Clearance Discount**.

### 5. Net Profit Saved ($N_{\text{saved}}$)
$$\text{Waste Loss Potential} = Q \times C$$
$$\text{Estimated Recovered Revenue} = Q \times \text{Discounted Selling Price } (P_{\text{rescue}})$$
$$N_{\text{saved}} = \text{Estimated Recovered Revenue} - \text{Waste Loss Potential}$$

---

## 💻 Recommended Tech Stack

* **Frontend:** React / Next.js with Tailwind CSS &amp; Lucide Icons (or Streamlit App)
* **Data Visualization:** Recharts / Chart.js / Plotly
* **Deployment:** Vercel / Netlify / Streamlit Community Cloud

---

## ⚙️ Local Setup Instructions

```bash
# Clone the public repository
git clone
