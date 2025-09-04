# E-Commerce Data Analysis (PostgreSQL)

## Project Overview
E-commerce data analysis using PostgreSQL by designing a relational database, structuring raw data, and writing SQL queries to reveal insights on revenue, customer behavior, shipments, and discounts, showcasing how SQL turns raw data into actionable business insights.

---

## Tools & Technologies
- PostgreSQL  
- SQL  
- pgAdmin / psql  

---

## Project Structure
- **schema.sql** → Creates database schema and defines relationships.  
- **load_data.sql** → Loads and prepares data from staging into structured tables.  
- **queries.sql** → Collection of SQL queries used for analysis and insights.  
- **cleanup.sql** → Optional script for resetting the database.  

---

## How to Run
1. Create a PostgreSQL database:  
   ```sql
   CREATE DATABASE ecommerce_shipping;
   \c ecommerce_shipping;

2. Run the schema file to create tables:
   ```sql
   \i schema.sql
   
3. Load and transform data:
   ```sql
   \i load_data.sql

4. Execute analysis queries:
   ```sql
   \i queries.sql

6. Clean the database:
   ```sql
   \i cleanup.sql
