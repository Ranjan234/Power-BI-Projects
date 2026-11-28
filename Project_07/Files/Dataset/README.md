# 🏥 Hospital Operations Dashboard (2023) | Power BI

An interactive Power BI dashboard that analyses hospital appointments, patient demographics, doctor workload, treatment costs and billing performance, and shows where the hospital is losing appointment slots and revenue.

![Overview & Appointments](https://github.com/Ranjan234/Power-BI-Projects/blob/main/Project_07/Files/Overview.png)

---

## 📌 Business Problem

Hospital management needs to know:

- How many booked appointments actually turn into completed visits?
- How many slots are lost to no-shows and cancellations?
- Which doctors, branches and treatments carry the most workload and revenue?
- How much of the billed amount has actually been collected?

## 🎯 Key Metrics

| Metric | Value |
|---|---|
| Total Appointments | 200 |
| Registered Patients | 50 (48 active) |
| Completion Rate | 23% |
| Lost Slot Rate (No-show + Cancelled) | 52% |
| Total Billed | 551.25K |
| Outstanding Amount | 377.82K |
| Average Bill | 2.76K |
| Appointments per Doctor | 20 |

## 🔍 Key Insights

**Appointments**
- Only **23%** of appointments were completed. **~52%** were lost to no-shows (26%) or cancellations (25.5%), and 25.5% were still scheduled.
- Appointment volume peaked in **April (25)** and was lowest in **September (11)**, with a general decline through the second half of the year.
- **MedCare Plus** covers the most appointments (84), followed by WellnessCorp (58), PulseSecure (36) and HealthIndia (22).
- Patients are **62% male / 38% female**, and the **25–34** age group is the largest (12 of 50 patients).

**Doctors, Treatments & Billing**
- **Sarah Taylor** has the heaviest workload (29 appointments), followed by David Taylor (25) and Alex Davis (24).
- **Chemotherapy** is the most booked treatment (49), while **MRI** has the highest average bill (3.22K).
- Only **31.46%** of the billed amount is *Paid*. **Pending (33.49%)** and **Failed (35.05%)** payments make up the rest, which is where the 377.82K outstanding comes from.
- **Central Hospital** handles the most appointments (84), but appointments per doctor are similar across Central Hospital and Eastside Clinic (21 each).
- Billing peaked in **April (64K)** and was lowest in **December (28K)**.
- Credit Card is the leading payment method (0.20M), followed by Insurance (0.18M) and Cash (0.17M).

## 🖥️ Dashboard Pages

### 1. Overview & Appointments
Appointment status, monthly trend, insurance provider split, patient gender and age distribution, and payment status by month. Slicers: **Month, Hospital Branch, Insurance**.

![Overview](https://github.com/Ranjan234/Power-BI-Projects/blob/main/Project_07/Files/Biliing.png)

### 2. Doctors, Treatments & Billing
Doctor workload, treatment volume vs. average bill, payment status and method, monthly billing, and branch-level workload. Slicers: **Month, Specialization, Status**.

![Doctors, Treatments & Billing](https://github.com/Ranjan234/Power-BI-Projects/blob/main/Project_07/Files/Biliing.png)

### 3. Drill-down example: Dermatology
Filtering by specialization updates every KPI and chart (Dermatology: Avg Bill 2.90K, Completion Rate 20%, Outstanding 137.38K).

![Dermatology filter](https://github.com/Ranjan234/Power-BI-Projects/blob/main/Project_07/Files/Page2.png)

## 🛠️ Tools & Skills Used

- **Power BI Desktop** for dashboard design and interactivity
- **DAX** for measures such as Completion Rate, Lost Slot Rate, Outstanding Amount and Appointments per Doctor
- **Power Query** for data cleaning and transformation
- Data modelling, slicers and page navigation buttons, KPI cards, drill-down analysis

> Edit this list to match exactly what you used (e.g. SQL, Excel, Python).

## 📂 Repository Structure

```
hospital-operations-dashboard/
├── README.md
├── hospital_operations_dashboard.pbix
├── data/
│   └── (dataset files, e.g. CSV)
└── images/
    ├── 01_overview_appointments.png
    ├── 02_doctors_treatments_billing.png
    └── 03_dermatology_filter.png
```

## 🚀 How to Use

1. Clone or download this repository.
2. Open `hospital_operations_dashboard.pbix` in
   [Power BI Desktop](https://app.powerbi.com/view?r=eyJrIjoiNmU5NjhiM2EtNWVlZC00NDQ2LWEyMDktYWQ5MTlmYWU1YTRlIiwidCI6Ijc1ODk4MjEwLWZiNTUtNDk2ZS1iMDEyLWUxYzAzZDEzYWI2MCJ9).
4. If prompted, update the data source path to the files in the `data/` folder.
5. Use the slicers and the navigation buttons to explore the three pages.

## 📊 Dataset

The data covers **200 appointments across 50 patients in 2023**, with fields for appointment status, doctor, specialization, treatment type, hospital branch, insurance provider, billing amount, payment status and payment method.

> Note: Add whether the dataset is **synthetic / sample data** or its original source.

## 💡 Recommendations

- Introduce **appointment reminders** and a **rebooking process** to cut the no-show and cancellation rate.
- Follow up on **pending and failed payments** to recover the 377.82K outstanding.
- Review **doctor and branch scheduling** to balance workload (e.g. Sarah Taylor at 29 appointments vs. Robert Davis at 13).
- Look into the **second-half decline** in appointments and the **December billing dip**.

## 👤 Author

**[Soumya Ranjan Sahoo]**
[LinkedIn](https://https://www.linkedin.com/in/soumyaranjansahoo0/) | [GitHub](https://github.com/Ranjan234) | [Email](mailto:soumyanalyst323@gmail.com)

⭐ If you found this project useful, consider giving it a 
