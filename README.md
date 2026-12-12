# 🌾 KisanNiti AI – Smart Agricultural Market Intelligence Platform

**Where. When. To Whom. Sell Smarter.**

An AI-powered agricultural market intelligence platform developed for **Smart India Hackathon (SIH) 2026**.

| Project Detail | Information |
|---|---|
| Project Name | KisanNiti AI |
| Hackathon | Smart India Hackathon 2026 |
| Problem Statement ID | SIH26132 |
| Theme | Agriculture, FoodTech & Rural Development |
| Category | Software |

## 📌 About the Project

Traditional agricultural market platforms mainly display mandi prices, but farmers often struggle to calculate their actual profit after transportation, loading and unloading, commission, storage, and spoilage expenses.

**KisanNiti AI** addresses this challenge through an intelligent agricultural market decision-support platform.

Instead of simply showing market prices, it calculates the expected net realization for farmers and helps them identify better selling opportunities.

The platform combines market price information, logistics calculations, machine learning-based price forecasting, and buyer matching to support better agricultural selling decisions.

## 🎯 Problem Statement

Farmers, especially small and marginal farmers, often face difficulties in identifying the most profitable market for their produce.

They need answers to three important questions:

1. **WHERE should I sell?** – Identify the mandi offering the best expected net profit.
2. **WHEN should I sell?** – Compare selling immediately with waiting for a better expected price.
3. **TO WHOM should I sell?** – Find suitable buyers based on crop, quantity, quality, distance, and payment terms.

## 💡 Proposed Solution

KisanNiti AI provides an integrated decision-support system that evaluates multiple selling opportunities.

It considers:
- Market selling prices.
- Transportation expenses.
- Loading and unloading costs.
- Mandi commission.
- Storage expenses.
- Expected spoilage losses.
- Future price predictions.
- Buyer requirements and matching scores.

The platform helps farmers make more informed selling decisions using expected net realization rather than listed prices alone.

## ✨ Key Features

### 1. Best Selling Opportunity Recommendation

- Identifies promising mandi options.
- Compares expected net realization.
- Displays estimated profit per kilogram.
- Provides reasons behind recommendations.

### 2. Expected Net Realization Calculator

Calculates the estimated amount a farmer may receive after expenses.

**Formula:**

```text
Gross Revenue = Quantity × Selling Price

Total Costs = Transportation
            + Loading/Unloading
            + Mandi Commission
            + Storage
            + Spoilage Loss

Net Realization = Gross Revenue - Total Costs
```

### 3. AI-Based Price Forecasting

Uses machine learning to analyze historical price trends and estimate future market prices.

Forecasting periods include:
- 3-day price prediction.
- 7-day price prediction.
- 15-day price prediction.

### 4. What-If Simulator

Allows farmers to compare different selling scenarios:

- Sell produce immediately.
- Wait for 3 days.
- Wait for 7 days.
- Sell at an alternative mandi.
- Sell directly to a buyer.

This helps farmers understand how different decisions may affect their expected profit.

### 5. Interactive Market Map

- Displays nearby agricultural markets.
- Shows market locations.
- Helps visualize distances between farmers and mandis.
- Supports location-based market comparison.

### 6. AI-Based Buyer Matching

Matches farmers with suitable buyers based on:

- Crop type.
- Produce quantity.
- Quality or grade.
- Distance.
- Payment terms.

### 7. FPO Collective Bargaining Dashboard

Supports Farmer Producer Organizations (FPOs) by aggregating produce from multiple farmers and helping them explore bulk-selling opportunities.

### 8. Role-Based Dashboards

Provides different interfaces for:

- Farmers.
- Farmer Producer Organizations (FPOs).
- Buyers.
- Administrators.

## 🏗️ System Architecture

The project follows a three-layer architecture.

```text
              React Frontend
             Vite + Tailwind CSS
                    |
               REST API
                    |
          Node.js + Express Backend
                    |
          -------------------------
          |                       |
      Database              Python ML Service
   SQLite / MySQL             FastAPI
                                  |
                           Scikit-Learn
                                  |
                       Price Forecasting
                       Buyer Matching
                       Opportunity Ranking
```

### Frontend

Responsible for the user interface, dashboards, market information, charts, maps, and simulation features.

### Backend

Handles API requests, authentication, user roles, net realization calculations, and recommendation logic.

### Machine Learning Service

Provides machine learning functionality for price forecasting, buyer matching, and opportunity ranking.

### Database

Stores application data, market information, user details, and related records.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Vite | Frontend development environment |
| Tailwind CSS | UI styling |
| Recharts | Data visualization |
| Leaflet | Interactive maps |
| Node.js | Backend runtime |
| Express.js | REST API development |
| Python | Machine learning service |
| FastAPI | ML API development |
| Scikit-Learn | Machine learning |
| SQLite / MySQL | Database |
| JavaScript | Application development |

## 📂 Project Structure

```text
SIH-2026/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
│
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   ├── db.js
│   │   └── index.js
│   └── package.json
│
├── ml-service/
│   ├── model.py
│   ├── main.py
│   └── requirements.txt
│
├── database/
│   ├── schema.sql
│   └── seed.sql
│
└── README.md
```

## 🚀 Installation and Setup

### Prerequisites

Install the following:

- Node.js and npm.
- Python 3.x.
- Git.
- SQLite or MySQL, depending on the configured database adapter.

### 1. Clone the Repository

```bash
git clone https://github.com/Ganesh-Machale/SIH-2026.git
```

### 2. Navigate to the Project

```bash
cd SIH-2026
```

### 3. Start the Backend

Open a terminal:

```bash
cd backend
npm install
npm start
```

Backend API:

```text
http://localhost:5000
```

### 4. Start the Machine Learning Service

Open another terminal:

```bash
cd ml-service
pip install -r requirements.txt
python main.py
```

ML service:

```text
http://localhost:8000
```

### 5. Start the Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL displayed by Vite in your browser.

## 🌱 Expected Impact

KisanNiti AI aims to:

- Help farmers make more informed selling decisions.
- Improve awareness of transportation and market expenses.
- Reduce dependence on listed mandi prices alone.
- Connect farmers with suitable buyers.
- Support collective bargaining through FPOs.
- Encourage data-driven agricultural marketing.

## 🔮 Future Enhancements

- Integration with official Agmarknet and e-NAM data sources.
- Multilingual support for Marathi, Hindi, and English.
- Voice-based agricultural assistant.
- More crop-specific price forecasting models.
- Real-time market data integration.
- Improved buyer verification.
- Mobile application for farmers.
- Weather-based agricultural market insights.

## 👨‍💻 Project Team

**Project:** KisanNiti AI  
**Hackathon:** Smart India Hackathon 2026

**Developer:** Ganesh Machale

GitHub: [Ganesh-Machale](https://github.com/Ganesh-Machale)

## 📌 Repository

[View KisanNiti AI on GitHub](https://github.com/Ganesh-Machale/SIH-2026)

---

**KisanNiti AI – Empowering Farmers with Data, AI, and Smarter Market Decisions.**
