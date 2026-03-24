# ✈️ Airline Operations Analytics Dashboard (Power BI)

## Overview
Built an end-to-end Power BI solution to analyze airline operations across flights, passengers, and ticketing systems. The dashboard transforms raw operational data into actionable insights for improving efficiency, reducing cancellations, and enhancing customer experience.

---

## Business Problem
Airlines operate in a complex environment with multiple moving parts—flight schedules, passenger management, and booking systems. Lack of centralized insights leads to inefficiencies, higher cancellations, and poor decision-making.

This project solves that by providing:
- Centralized performance tracking  
- Booking conversion analysis  
- Operational efficiency insights  

---

## Dataset
Three relational datasets were integrated:
- **Flight Information**: FlightID, FlightNumber, Airline, Destination, Status  
- **Passenger Information**: PassengerID, FlightID, SeatNumber  
- **Ticket Information**: TicketID, FlightID, BookingStatus  

**Data Volume:** ~200+ flights, 100+ passengers, 50+ bookings  
**Granularity:** Flight-level and passenger-level analysis  

---

## Data Engineering & Modeling
- Cleaned and transformed data using **Power Query** (removed duplicates, handled nulls, standardized schema)
- Designed a **relational data model** using FlightID as primary key  
- Established **1-to-many relationships** across all datasets  
- Optimized model for fast query performance  

---

## Feature Engineering
- Created **FlightCategory**:
  - Best → On-time flights  
  - To Be Improved → Delayed/Cancelled  
- Extracted numeric flight identifiers using transformation logic  
- Enabled segmentation of high vs low performing flights  

---

## DAX & Metrics
Developed key KPIs using DAX:
- Total Passengers  
- Total Tickets Booked  
- Total Flights  
- High-Performance Flights (Filtered Table)

These metrics power all dashboard insights and decision-making layers.

---

## Dashboard & Analytics
Designed an interactive dashboard with:
- KPI Cards → Total Flights (200), Passengers (100), Tickets (50)  
- Passenger distribution by airline  
- Booking status analysis (Confirmed vs Cancelled vs Pending)  
- Airline vs Destination performance matrix  
- Dynamic filtering using slicers  

---

## Advanced Features
- Implemented **Row-Level Security (RLS)** → airline-specific access control  
- Configured **automated daily refresh (5 PM)** using Power BI Service  
- Built scalable dashboard architecture for future integration  

---

## Key Insights
- **Airline A leads passenger volume (30 passengers)** → highest market share  
- **Airline B shows strongest conversion (~50% confirmed bookings)**  
- Airlines C & D show **higher cancellation rates** → operational inefficiencies  
- Flight classification exposed **underperforming routes requiring optimization**  

---

## Business Impact
- Improved visibility into airline performance across multiple KPIs  
- Identified **conversion gaps and cancellation bottlenecks**  
- Enabled **data-driven prioritization of airlines and routes**  
- Reduced manual reporting effort through automation and scheduling  

---

## Tools & Technologies
- Power BI Desktop  
- Power Query  
- DAX (Data Analysis Expressions)  
- Power BI Service  

---

## How to Use
1. Open the `.pbix` file in Power BI Desktop  
2. Explore dashboard pages  
3. Use slicers to filter by airline or destination  

---

## Project Highlights (Resume Ready)
- Built an interactive Power BI dashboard analyzing 3 relational datasets, enabling real-time airline performance tracking  
- Developed DAX-driven KPIs and segmentation logic to identify high-performing vs underperforming flights  
- Implemented Row-Level Security and automated refresh, improving data accessibility and reducing manual effort  

---

## Author
**Harsh Pandey**
