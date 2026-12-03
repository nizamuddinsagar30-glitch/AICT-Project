# Airline Management System Lab

**Name:** Nizamudin
**Roll No:** BSDS/fa26/035
**Course:** AICT
**GitHub Repository:** https://github.com/nizamuddinsagar30-glitch/AICT-Project.git

## About the Project

This is an open-ended lab on airline data analysis using Microsoft Excel. The workbook contains flight, booking and expense data for a domestic airline. Formulas and charts are used to analyse passengers, load factor, revenue, payments and expenses, and the work is stored in this GitHub repository using version control.

## Files

| File | Description |
|---|---|
| `Airline_Management_System_New_Data_Completed.xlsx` | Excel workbook with the dataset, formulas and charts |
| `README.md` | Project description, summary and assumptions |

## Workbook Structure

| Sheet | Records | What it contains |
|---|---|---|
| Flights | 20 flights | Route, aircraft, seat capacity, passengers, average fare, status, load factor, estimated revenue and a performance analysis block |
| Bookings | 25 bookings | Class, ticket amount, payment status, booking channel, booking analysis and channel summary |
| Expenses | 25 records | Expense category and amount, with totals for each category |

Each sheet also has one chart with a short interpretation.

## Summary of Results

| Measure | Result |
|---|---|
| Total passengers | 2,061 |
| Total seat capacity | 2,610 |
| Overall load factor | 79.0% |
| Estimated flight revenue | 38,136,600 PKR |
| Total operating expenses | 5,731,000 PKR |
| Estimated operating result | 32,405,600 PKR |
| Delayed flights | 2 |
| Cancelled flights | 2 |

### Bookings

| Payment status | Bookings | Amount (PKR) |
|---|---|---|
| Paid | 17 | 450,600 |
| Pending | 4 | 54,100 |
| Refunded | 4 | 70,000 |
| **Total** | **25** | **574,700** |

Booking channels: Website 9, Mobile App 7, Travel Agent 5, Counter 4.

### Expenses

| Category | Amount (PKR) |
|---|---|
| Fuel | 5,127,000 |
| Crew | 235,000 |
| Maintenance | 120,000 |
| Airport Fees | 126,000 |
| Catering | 123,000 |
| **Total** | **5,731,000** |

Fuel is the largest cost, about 89.5% of total expenses.

## Charts

1. **Passengers by Flight:** compares passenger counts across flights. Cancelled flights have zero passengers.
2. **Booking Amount by Payment Status:** compares paid, pending and refunded amounts.
3. **Operating Expenses by Category:** shows which cost area is largest.

## Assumptions

- No records were deleted. Cancelled, pending and refunded records are kept in the data.
- Estimated revenue = Passengers x Average Fare for each flight.
- Cancelled flights have 0 passengers, so their revenue is 0.
- Pending and refunded amounts are not treated as collected revenue.
- The Bookings sheet is a sample of 25 bookings, so it is used for payment and channel analysis, not for total revenue.
- Flights PK217, PK218, PK219 and PK220 have no expense record, so total expenses may be lower than the real cost.

## Tools Used

- Microsoft Excel (formulas such as SUM, SUMIF, SUMPRODUCT, COUNTIF, AVERAGE and IFERROR, plus charts)
- Git and GitHub for version control
