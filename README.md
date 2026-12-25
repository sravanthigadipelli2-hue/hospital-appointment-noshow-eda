# Hospital Appointment No-Show — Exploratory Data Analysis (EDA)

## Project Overview
Missed medical appointments reduce clinic efficiency and delay patient care. This project performs an **Exploratory Data Analysis (EDA)** in a Jupyter Notebook using Python, Pandas, Matplotlib, and Seaborn to identify the primary drivers behind patient no-shows.

## Key Findings
1. **SMS Reminders Cut No-Shows Dramatically:** Patients who did **not** receive an SMS reminder had a **100% no-show rate**, compared to only **11.1%** among patients who received a reminder.
2. **Long Waiting Periods Increase Drop-Offs:** No-show patients waited an average of **16.9 days** between booking and appointment, whereas attending patients waited an average of **3.1 days**.
3. **Age & Chronic Condition Factor:** Older patients (avg. age **55.6 years**) with chronic conditions attended consistently, while younger patients booking far in advance showed higher attrition.

## Recommendations
* Automate SMS/WhatsApp reminders 48 hours and 24 hours prior to appointments.
* Flag bookings with lead times > 10 days for proactive front-desk confirmation calls.

## Tech Stack
* **Environment:** Jupyter Notebook / Google Colab
* **Libraries:** Python 3, Pandas, Matplotlib, Seaborn
