# Customer Behavior Analytics Dashboard

A Streamlit web app where you upload a retail transaction CSV and instantly get an interactive dashboard: filters, charts, business insights, and downloadable CSV and PDF outputs.

## Features

- **CSV upload**: upload a customer shopping dataset directly in the browser
- **Data cleaning**: removes duplicate rows and rows with missing values, and parses the invoice date
- **Sidebar filters**: filter by gender, category, shopping mall and payment method
- **KPI cards**: total sales, number of customers, average age, number of categories
- **6 interactive Plotly charts**:
  - Sales by category
  - Gender distribution
  - Revenue by shopping mall
  - Payment method distribution
  - Age distribution
  - Monthly sales trend
- **Business insights**: top category, top mall, most popular payment method, average purchase, total items sold, most common age
- **Exports**: download the filtered data as CSV, or generate a PDF summary report

## Tech Stack

Python, Streamlit, Pandas, Plotly, ReportLab

## Project Structure

| File | Purpose |
|---|---|
| `app.py` | Main Streamlit app: page layout, filters, and downloads |
| `preprocessing.py` | `clean_data()`: removes duplicates and nulls, parses dates |
| `analytics.py` | Calculates dashboard metrics and business insights |
| `visualization.py` | Plotly chart functions |
| `reports.py` | PDF report generation with ReportLab |
| `requirements.txt` | Python dependencies |

## Required CSV Columns

The app looks up columns by name, so your CSV must contain these headers:

```
customer_id, invoice_date, quantity, price, age, gender, category, shopping_mall, payment_method
```

Example rows:

```
customer_id,invoice_date,quantity,price,age,gender,category,shopping_mall,payment_method
C101,05/08/2022,2,150.5,28,Female,Clothing,Kanyon,Credit Card
C102,12/11/2021,1,300.0,35,Male,Shoes,Metrocity,Cash
```

Dates are read day-first (DD/MM/YYYY).

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/rahulchitram/customer_behavior_analytics.git
   cd customer_behavior_analytics
   ```
2. (Optional) Create a virtual environment:
   ```bash
   python -m venv venv
   venv\Scripts\activate      # Windows
   source venv/bin/activate   # macOS / Linux
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Start the app:
   ```bash
   streamlit run app.py
   ```
5. Open the link shown in the terminal and upload your CSV.


## Author

Chitram Rahul, B.Tech Civil Engineering, NIT Warangal
