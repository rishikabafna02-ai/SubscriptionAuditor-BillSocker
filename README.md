# SubscriptionAuditor-BillSocker

# Subscription Auditor & Alert System

A Python tool that helps people avoid "bill shock" from forgotten free trials
and unnoticed recurring charges.

## Problem
People sign up for services like Netflix, Spotify or Adobe, forget to cancel
trials, and lose track of how much their subscriptions cost each month.

## Planned Features
- Read a standard transaction history file (CSV)
- Model each subscription as a Python object
- Alert on upcoming renewals and ending free trials
- Detect price increases
- Show total monthly and yearly spend in an alert file

## Current Status
🚧 Work in progress
- [x] Load transactions from CSV
- [x] Subscription class
- [ ] Renewal date calculation
- [ ] Price spike detection
- [ ] Alert file generation

## Tech Stack
Python 3, `csv`, `datetime`

## How to Run
```
python main.py
```

## Sample Data
`data/transactions.csv` contains made-up transactions for testing.
