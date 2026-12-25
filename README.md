# Tailor-Track
Desktop Tailor Shop Management system in python with a CustomTkinter Dashboard to track Customers,orders and payments
# TailorTrack: Tailor Shop Management System

A Python desktop app that helps small tailor shops replace paper registers
with organized digital records. Built for the MGT173 Programming Language
course at COMSATS University Islamabad.

## The problem
Many tailor shops track measurements, orders and payments on paper slips or
from memory, which leads to lost measurements, missed deadlines and payment
disputes.

## Features
- Customer profiles with saved measurements (add, search, update, delete)
- Orders with delivery dates and status tracking
  (Pending, In Progress, Ready, Delivered)
- Payment tracking with advance, remaining balance and auto status
- Live dashboard: customers, orders, revenue collected, pending work
- Auto-generated IDs (C001, O001, P001)
- Data saved to text files, so nothing is lost when the app closes

## Tech
Python, CustomTkinter, OOP, file handling, input validation

## Versions
- `gui/`: desktop app with dashboard (CustomTkinter)
- `cli/`: command-line version
- `data/`: sample data files

## How to run
1. Install Python 3
2. `pip install customtkinter`
3. Run `python tailortrack_v2.py` from the `gui` folder

## My role
Team lead (group of 5). Built the GUI independently and co-developed the CLI.

## Screenshots
(Add your images here)

## Future improvements
Move storage from text files to SQLite, and add full exception handling.
