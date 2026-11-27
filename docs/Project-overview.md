# SolarGrid - Solar Energy Management Platform

## 1. Project Overview:
SolarGrid is a web-based Solar Energy Management Platform designed to monitor, manage, and analyze electricity consumption and solar energy generation.

The platform enables electricity providers to manage customers, monitor energy readings, track electricity imported from and exported to the grid, calculate solar credits, and generate electricity bills.

It provides administrators and operators with centralized control over energy operations while allowing customers to monitor their electricity usage, solar generation, credits, and billing information through a dedicated dashboard.

The system aims to improve transparency, operational efficiency, energy tracking, and billing accuracy.

## 2. Business Problem
Traditional electricity management processes often rely on spreadsheets and manual operations for maintaining customer records, calculating energy consumption, tracking solar generation, managing grid imports and exports, and generating electricity invoices.

As the number of customers increases, these manual processes become difficult to manage and can lead to calculation errors, inconsistent records, delayed billing, and difficulties in tracking payments.

Managing different customer types, including regular electricity consumers, solar energy producers, and customers who both consume and export electricity, adds further complexity.

SolarGrid aims to solve these problems by providing a centralized platform that automates energy calculations, customer management, solar credit tracking, billing, and payment status monitoring.

## 3. Target Users
   ### i. Administrator
Manages the complete platform, including customers, operators,
tariffs, billing and system configurations.

   ### ii. Operator
Manages meter readings, verifies energy data,
generates bills and monitors operational activities.

   ### iii. Customer
Views electricity consumption, solar generation,
grid import/export, solar credits and electricity bills.

   ### iv. Customer Categories

- CONSUMER: Only consumes electricity.
- PRODUCER: Generates and exports solar electricity.
- PROSUMER: Generates and consumes solar electricity
  and may export excess energy.

## 4. Project Objectives
The main objectives of SolarGrid are:

1. Automate electricity consumption and solar generation calculations.
2. Maintain centralized customer and meter information.
3. Track electricity imported from and exported to the grid.
4. Calculate solar credits based on configurable export rates.
5. Generate accurate electricity bills automatically.
6. Maintain customer payment records and payment statuses.
7. Provide dashboards and reports for monitoring energy usage and revenue.
8. Ensure secure access through role-based authentication and authorization.
9. Build a scalable and maintainable platform that can evolve as business requirements grow.

## 5. Core Features
### i. Authentication and Authorization
- Secure login and logout.
- JWT-based authentication.
- Role-based access control.

### ii. Customer Management
- Register and manage customers.
- Maintain customer profiles.
- Assign customer categories.

### iii. Meter Management
- Register electricity meters.
- Associate meters with customer accounts.
- Maintain meter information and status.

### iv. Energy Reading Management
- Record electricity consumption.
- Record solar generation.
- Track grid import and export.
- Validate energy readings.

### v. Tariff Management
- Configure electricity import rates.
- Configure solar export credit rates.
- Maintain tariff history.

### vi. Solar Credit Management
- Calculate export credits.
- Maintain customer credit balances.
- Track credit transactions.

### vii. Billing Management
- Generate monthly electricity bills.
- Calculate energy charges and applicable credits.
- Maintain invoice history.

### viii. Payment Management
- Record customer payments.
- Track pending, paid and overdue bills.

### ix. Dashboard and Reports
- Display energy statistics.
- Monitor electricity consumption and generation.
- Display revenue and billing reports.

## 6. Project Scope
### In Scope
- Customer and meter management.
- Electricity consumption and solar generation tracking.
- Grid import and export calculations.
- Configurable electricity tariffs.
- Solar credit calculation and management.
- Monthly electricity billing.
- Payment status tracking.
- Role-based access control.
- Energy and revenue dashboards.

### Out of Scope (Initial Version)
- Direct electricity meter hardware integration.
- Real-time IoT monitoring.
- Actual online payment processing.
- Mobile applications.
- Integration with external electricity provider systems.

These features may be considered for future versions.