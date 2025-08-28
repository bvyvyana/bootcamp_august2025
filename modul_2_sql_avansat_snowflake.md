# 📚 MODULUL 2: SQL AVANSAT ÎN SNOWFLAKE
## Documentație Detaliată cu Exerciții Practice

---

## 🎯 **OBIECTIVELE MODULULUI**
- Stăpânirea features-urilor SQL specifice Snowflake
- Lucrul cu semi-structured data (JSON, XML)
- Implementarea External Tables și Materialized Views
- Optimizarea query-urilor complexe

---

## 📖 **TEORIE - FEATURES SQL SPECIFICE SNOWFLAKE**

### **2.1 Semi-Structured Data în Snowflake**

Snowflake oferă suport nativ pentru date semi-structurate, eliminând necesitatea de a le transforma în format tabular.

#### **JSON Data Type**
- **Caracteristici**:
  - Stocare nativă JSON
  - Query-uri directe pe JSON
  - Indexare automată
  - Parsing optimizat

#### **XML Data Type**
- **Caracteristici**:
  - Stocare nativă XML
  - XPath queries
  - Schema validation
  - Transformare în JSON

#### **Parquet Support**
- **Avantaje**:
  - Compresie eficientă
  - Schema evolution
  - Columnar storage
  - Query performance optimizat

---

### **2.2 External Tables și Stages**

#### **External Tables**
- **Definiție**: Tabele care referă date stocate extern (S3, Azure Blob, GCS)
- **Avantaje**:
  - Nu ocupă storage Snowflake
  - Acces direct la date externe
  - Schema flexibility
  - Cost optimization

#### **Stages**
- **Tipuri**:
  - **Internal Stage**: Stocare în Snowflake
  - **External Stage**: Stocare externă (S3, etc.)
  - **User Stage**: Stage personal pentru fiecare user
  - **Table Stage**: Stage specific unui tabel

---

### **2.3 Materialized Views și Secure Views**

#### **Materialized Views**
- **Definiție**: Views pre-compute care stochează rezultatele
- **Avantaje**:
  - Query performance îmbunătățit
  - Refresh automat
  - Cost reduction
  - Consistency garantată

#### **Secure Views**
- **Definiție**: Views care ascund logica de business
- **Caracteristici**:
  - Row-level security
  - Column masking
  - Audit logging
  - Performance optimization

---

## 🛠️ **EXERCIȚII PRACTICE**

### **EXERCIȚIUL 1: Lucrul cu JSON Data**

#### **Pașii:**
1. **Creează un warehouse și o bază de date**
   ```sql
   USE WAREHOUSE MY_FIRST_WAREHOUSE;
   CREATE DATABASE IF NOT EXISTS JSON_DEMO;
   USE DATABASE JSON_DEMO;
   CREATE SCHEMA IF NOT EXISTS JSON_SCHEMA;
   USE SCHEMA JSON_SCHEMA;
   ```

2. **Creează un tabel cu coloană JSON**
   ```sql
   CREATE TABLE customer_profiles (
       customer_id INTEGER PRIMARY KEY,
       profile_data VARIANT,
       created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP()
   );
   ```

3. **Inserează date JSON**
   ```sql
   INSERT INTO customer_profiles (customer_id, profile_data) VALUES
   (1, '{"name": "John Doe", "age": 30, "preferences": {"category": "electronics", "brands": ["Apple", "Samsung"]}, "address": {"city": "New York", "country": "USA"}}'),
   (2, '{"name": "Jane Smith", "age": 25, "preferences": {"category": "fashion", "brands": ["Nike", "Adidas"]}, "address": {"city": "London", "country": "UK"}}'),
   (3, '{"name": "Bob Johnson", "age": 35, "preferences": {"category": "books", "brands": ["Penguin", "Random House"]}, "address": {"city": "Toronto", "country": "Canada"}}');
   ```

4. **Query JSON data cu dot notation**
   ```sql
   SELECT 
       customer_id,
       profile_data:name::STRING as customer_name,
       profile_data:age::INTEGER as age,
       profile_data:preferences:category::STRING as category,
       profile_data:address:city::STRING as city
   FROM customer_profiles;
   ```

5. **Query JSON arrays**
   ```sql
   SELECT 
       customer_id,
       profile_data:name::STRING as customer_name,
       ARRAY_SIZE(profile_data:preferences:brands) as brand_count,
       profile_data:preferences:brands[0]::STRING as first_brand
   FROM customer_profiles;
   ```

#### **Rezultatul așteptat:**
- Tabel cu date JSON
- Query-uri pe structura JSON
- Acces la nested objects și arrays

---

### **EXERCIȚIUL 2: External Tables și Stages**

#### **Pașii:**
1. **Creează un External Stage (simulat cu date locale)**
   ```sql
   -- Pentru demo, vom crea un stage intern
   CREATE STAGE json_file_stage;
   ```

2. **Creează un fișier JSON de test**
   ```sql
   -- Creează un tabel cu date care să simuleze un fișier extern
   CREATE TABLE external_data_source (
       file_content VARIANT,
       file_name STRING,
       loaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP()
   );
   
   INSERT INTO external_data_source (file_content, file_name) VALUES
   ('{"product_id": 101, "name": "Laptop", "price": 999.99, "category": "Electronics"}', 'products_001.json'),
   ('{"product_id": 102, "name": "Mouse", "price": 29.99, "category": "Electronics"}', 'products_002.json'),
   ('{"product_id": 103, "name": "Keyboard", "price": 79.99, "category": "Electronics"}', 'products_003.json');
   ```

3. **Creează un External Table**
   ```sql
   CREATE EXTERNAL TABLE products_external (
       product_id INTEGER,
       name STRING,
       price DECIMAL(10,2),
       category STRING
   )
   LOCATION = (@json_file_stage)
   FILE_FORMAT = (TYPE = 'JSON');
   ```

4. **Query External Table**
   ```sql
   SELECT * FROM products_external;
   ```

#### **Rezultatul așteptat:**
- Stage creat
- External table creat
- Acces la date externe

---

### **EXERCIȚIUL 3: Materialized Views**

#### **Pașii:**
1. **Creează un tabel de bază cu multe date**
   ```sql
   CREATE TABLE sales_transactions (
       transaction_id INTEGER PRIMARY KEY,
       customer_id INTEGER,
       product_id INTEGER,
       quantity INTEGER,
       unit_price DECIMAL(10,2),
       transaction_date DATE,
       region STRING
   );
   
   -- Inserează date de test
   INSERT INTO sales_transactions 
   SELECT 
       SEQ4() as transaction_id,
       MOD(SEQ4(), 100) + 1 as customer_id,
       MOD(SEQ4(), 50) + 1 as product_id,
       MOD(SEQ4(), 10) + 1 as quantity,
       RANDOM() * 1000 + 10 as unit_price,
       DATEADD('day', MOD(SEQ4(), 365), '2023-01-01') as transaction_date,
       CASE MOD(SEQ4(), 4) 
           WHEN 0 THEN 'North'
           WHEN 1 THEN 'South'
           WHEN 2 THEN 'East'
           ELSE 'West'
       END as region
   FROM TABLE(GENERATOR(ROWCOUNT => 10000));
   ```

2. **Creează un Materialized View**
   ```sql
   CREATE MATERIALIZED VIEW sales_summary_mv AS
   SELECT 
       region,
       DATE_TRUNC('month', transaction_date) as month,
       COUNT(*) as transaction_count,
       SUM(quantity * unit_price) as total_revenue,
       AVG(unit_price) as avg_unit_price
   FROM sales_transactions
   GROUP BY region, DATE_TRUNC('month', transaction_date);
   ```

3. **Testează performanța**
   ```sql
   -- Query pe tabelul de bază
   SELECT 
       region,
       DATE_TRUNC('month', transaction_date) as month,
       COUNT(*) as transaction_count,
       SUM(quantity * unit_price) as total_revenue
   FROM sales_transactions
   GROUP BY region, DATE_TRUNC('month', transaction_date)
   ORDER BY region, month;
   
   -- Query pe materialized view
   SELECT * FROM sales_summary_mv
   ORDER BY region, month;
   ```

4. **Verifică refresh-ul automat**
   ```sql
   -- Inserează date noi
   INSERT INTO sales_transactions VALUES
   (10001, 1, 1, 5, 100.00, CURRENT_DATE(), 'North');
   
   -- Verifică dacă materialized view-ul s-a actualizat
   SELECT * FROM sales_summary_mv 
   WHERE region = 'North' 
   AND month = DATE_TRUNC('month', CURRENT_DATE());
   ```

#### **Rezultatul așteptat:**
- Tabel cu 10,000 de înregistrări
- Materialized view creat
- Comparație de performanță
- Refresh automat verificat

---

### **EXERCIȚIUL 4: Secure Views și Row-Level Security**

#### **Pașii:**
1. **Creează un tabel cu date sensibile**
   ```sql
   CREATE TABLE employee_salaries (
       employee_id INTEGER PRIMARY KEY,
       first_name STRING,
       last_name STRING,
       department STRING,
       salary DECIMAL(10,2),
       manager_id INTEGER
   );
   
   INSERT INTO employee_salaries VALUES
   (1, 'John', 'Doe', 'Engineering', 80000, NULL),
   (2, 'Jane', 'Smith', 'Engineering', 75000, 1),
   (3, 'Bob', 'Johnson', 'Marketing', 65000, NULL),
   (4, 'Alice', 'Brown', 'Marketing', 60000, 3),
   (5, 'Charlie', 'Wilson', 'HR', 55000, NULL);
   ```

2. **Creează un Secure View**
   ```sql
   CREATE SECURE VIEW employee_info AS
   SELECT 
       employee_id,
       first_name,
       last_name,
       department,
       CASE 
           WHEN CURRENT_USER() = 'ADMIN' THEN salary
           ELSE NULL
       END as salary,
       manager_id
   FROM employee_salaries;
   ```

3. **Testează Secure View-ul**
   ```sql
   -- Test cu user normal
   SELECT * FROM employee_info;
   
   -- Test cu user admin (simulat)
   -- În practică, acest lucru se face cu role-uri diferite
   ```

4. **Implementează Row-Level Security**
   ```sql
   -- Creează o policy pentru a permite managerilor să vadă doar angajații lor
   CREATE ROW ACCESS POLICY manager_policy AS (manager_id INTEGER)
   RETURNS BOOLEAN ->
   CURRENT_USER() = 'ADMIN' OR 
   EXISTS (
       SELECT 1 FROM employee_salaries e2 
       WHERE e2.employee_id = manager_id
   );
   
   ALTER TABLE employee_salaries ADD ROW ACCESS POLICY manager_policy ON (manager_id);
   ```

#### **Rezultatul așteptat:**
- Tabel cu date sensibile
- Secure view creat
- Row-level security implementat
- Testarea securității

---

### **EXERCIȚIUL 5: Query Optimization cu Snowflake Features**

#### **Pașii:**
1. **Creează un tabel cu date complexe**
   ```sql
   CREATE TABLE product_catalog (
       product_id INTEGER PRIMARY KEY,
       name STRING,
       description STRING,
       attributes VARIANT,
       tags ARRAY,
       created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP()
   );
   
   INSERT INTO product_catalog VALUES
   (1, 'Gaming Laptop', 'High-performance gaming laptop', 
    '{"brand": "Alienware", "gpu": "RTX 4080", "ram": "32GB"}',
    ['gaming', 'laptop', 'high-end']),
   (2, 'Wireless Mouse', 'Ergonomic wireless mouse',
    '{"brand": "Logitech", "battery": "6 months", "dpi": "12000"}',
    ['mouse', 'wireless', 'ergonomic']),
   (3, 'Mechanical Keyboard', 'RGB mechanical keyboard',
    '{"brand": "Corsair", "switches": "Cherry MX Red", "layout": "full-size"}',
    ['keyboard', 'mechanical', 'rgb']);
   ```

2. **Optimizează query-urile cu Snowflake features**
   ```sql
   -- Query cu JSON path optimization
   SELECT 
       product_id,
       name,
       attributes:brand::STRING as brand,
       attributes:gpu::STRING as gpu
   FROM product_catalog
   WHERE attributes:brand::STRING = 'Alienware';
   
   -- Query cu array functions
   SELECT 
       product_id,
       name,
       ARRAY_CONTAINS('gaming', tags) as is_gaming,
       ARRAY_SIZE(tags) as tag_count
   FROM product_catalog
   WHERE ARRAY_CONTAINS('gaming', tags);
   
   -- Query cu window functions
   SELECT 
       product_id,
       name,
       attributes:brand::STRING as brand,
       ROW_NUMBER() OVER (PARTITION BY attributes:brand::STRING ORDER BY created_at) as brand_rank
   FROM product_catalog;
   ```

3. **Analizează planul de execuție**
   ```sql
   EXPLAIN 
   SELECT 
       product_id,
       name,
       attributes:brand::STRING as brand
   FROM product_catalog
   WHERE attributes:brand::STRING = 'Alienware';
   ```

#### **Rezultatul așteptat:**
- Tabel cu date complexe
- Query-uri optimizate
- Analiza planului de execuție
- Înțelegerea optimizărilor Snowflake

---

## 📊 **EXERCIȚIU AVANSAT: Data Pipeline cu Snowflake Features**

### **Scopul:**
Să construiești un pipeline complet de date folosind toate features-urile învățate.

#### **Pașii:**
1. **Creează un pipeline de date**
   ```sql
   -- 1. Creează un stage pentru fișiere
   CREATE STAGE data_pipeline_stage;
   
   -- 2. Creează un tabel pentru raw data
   CREATE TABLE raw_customer_data (
       data VARIANT,
       file_name STRING,
       loaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP()
   );
   
   -- 3. Creează un materialized view pentru data procesată
   CREATE MATERIALIZED VIEW processed_customer_data AS
   SELECT 
       data:customer_id::INTEGER as customer_id,
       data:name::STRING as name,
       data:email::STRING as email,
       data:preferences:category::STRING as category,
       ARRAY_SIZE(data:preferences:brands) as brand_count,
       loaded_at
   FROM raw_customer_data;
   
   -- 4. Creează un secure view pentru business users
   CREATE SECURE VIEW customer_analytics AS
   SELECT 
       customer_id,
       name,
       category,
       brand_count,
       loaded_at
   FROM processed_customer_data;
   ```

2. **Testează pipeline-ul**
   ```sql
   -- Inserează date de test
   INSERT INTO raw_customer_data (data, file_name) VALUES
   ('{"customer_id": 1, "name": "John", "email": "john@email.com", "preferences": {"category": "electronics", "brands": ["Apple", "Samsung"]}}', 'customers_001.json'),
   ('{"customer_id": 2, "name": "Jane", "email": "jane@email.com", "preferences": {"category": "fashion", "brands": ["Nike"]}}', 'customers_002.json');
   
   -- Verifică pipeline-ul
   SELECT * FROM customer_analytics;
   ```

---

## 🧹 **CLEANUP ȘI BEST PRACTICES**

### **Curățarea Resurselor:**
```sql
-- Șterge toate obiectele create
USE DATABASE JSON_DEMO;
DROP SCHEMA IF EXISTS JSON_SCHEMA CASCADE;
DROP DATABASE IF EXISTS JSON_DEMO;

-- Sau folosește DROP SCHEMA CASCADE pentru a șterge tot
```

### **Best Practices Învățate:**
1. **JSON Data**
   - Folosește dot notation pentru acces eficient
   - Cast la tipurile corecte pentru performanță
   - Evită nested queries complexe

2. **External Tables**
   - Folosește pentru date care nu trebuie stocate în Snowflake
   - Optimizează file formats pentru query performance
   - Monitorizează costurile de scanare

3. **Materialized Views**
   - Creează pentru query-uri frecvente
   - Monitorizează refresh-ul automat
   - Balancează între storage cost și query performance

4. **Secure Views**
   - Implementează pentru data privacy
   - Combina cu row-level security
   - Testează securitatea în mod regulat

---

## ❓ **QUIZ FINAL**

**Quiz-ul pentru acest modul se află în fișierul separat: `quiz_uri_snowflake_bootcamp.md`**

**Recomandare**: Completează exercițiile practice și apoi testează-ți cunoștințele cu quiz-ul din fișierul dedicat.

---

## 📚 **RESURSE SUPLIMENTARE**

### **Documentație Oficială:**
- [Snowflake Semi-structured Data](https://docs.snowflake.com/en/user-guide/semistructured-concepts.html)
- [External Tables](https://docs.snowflake.com/en/user-guide/tables-external.html)
- [Materialized Views](https://docs.snowflake.com/en/user-guide/views-materialized.html)

### **Video Tutorials:**
- Snowflake University: "Working with Semi-structured Data"
- Snowflake Community: "Advanced SQL Features"

### **Practice Labs:**
- Snowflake JSON Data Processing
- Snowflake External Tables Lab

---

## 🚀 **URMĂTORUL PAS**

**Modulul 3: Data Engineering în Snowflake**
- Snowpipe pentru data ingestion
- Stored Procedures și UDFs
- Tasks și Streams pentru orchestration

---

*Felicitări pentru completarea celui de-al doilea modul! Ai acum expertiza în features-urile SQL avansate specifice Snowflake.* 🎉
