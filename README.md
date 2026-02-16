# CASE_STUDY.md
# Case Study: Tejas Eye Hospital
**Objective:** Optimize a PHP/SQL infrastructure handling 100,000+ live patient records.

### The Problem
The legacy system experienced significant lag and potential timeouts when querying large datasets, affecting hospital efficiency.

### My Solution
- Implemented **Batch Processing** in PHP to handle 1,000 records at a time, preventing memory exhaustion.
- Performed **SQL Indexing** and 'Database Surgery' to remove 150MB of orphaned data.
- Optimized the SQL engine to ensure real-time data retrieval for 100k+ entries.

### Results
- **Zero Downtime** during the migration and optimization process.
- **Fast Search Results** for hospital staff, even with a massive database.
- **Improved Security** and data integrity for patient records.
