# Tailor-Track
Desktop Tailor Shop Management system in python with a CustomTkinter Dashboard to track Customers,orders and payments
# TailorTrack: Tailor Shop Management System

A Python desktop app that helps small tailor shops replace paper registers
and memory with organized digital records. Built for the MGT173 Programming
Language course at COMSATS University Islamabad.

## The problem
Many tailor shops track measurements, orders and payments on paper slips or
from memory. This leads to lost measurements, missed deadlines and payment
disputes. TailorTrack keeps everything in one place.

## Features
- Customer profiles with saved measurements (add, search, update, delete)
- Orders with delivery dates and status tracking
  (Pending, In Progress, Ready, Delivered)
- Payment tracking with advance, remaining balance and automatic status
- Live dashboard showing customers, orders, revenue collected and pending work
- Auto-generated IDs (C001 for customers, O001 for orders, P001 for payments)
- Data saved to text files, so nothing is lost when the app closes

## Tech
Python, CustomTkinter, object-oriented programming, file handling,
input validation

## Files
- `tailortrack_v2 (1).py`: desktop GUI app with dashboard (CustomTkinter)
- `PL-(TaliorTracker).ipynb`: command-line version (Jupyter Notebook)
- `sample_data.py`: script that fills the app with sample data
- `customers.txt`, `orders.txt`, `payments.txt`: data files (sample data only)

## How to run
1. Install Python 3
2. Install the GUI library: `pip install customtkinter`
3. Keep all the files in the same folder
4. Start the GUI: `python "tailortrack_v2 (1).py"`
5. For the CLI version, open the `.ipynb` file in Jupyter Notebook or
   Google Colab and run the cells
## Screenshots
## Screenshots

### Dashboard
![Dashboard](screenshots/dashboard.png)

### Customers
![Customers](screenshots/customers.png)

### Orders
![Orders](screenshots/orders.png)

### Payments
![Payments](screenshots/payments.png)

## My role
Team lead of a 5-person group project. I built the GUI independently,
co-developed the CLI version, and helped teammates understand the code.

## Future improvements
- Move storage from text files to a database (SQLite)
- Add full exception handling across all modules
- Add monthly revenue reports and charts
