# 📚 MODULUL 3: DATA ENGINEERING ÎN SNOWFLAKE
## Documentație Detaliată cu Exerciții Practice

---

## 🎯 **OBIECTIVELE MODULULUI**
- Implementarea Snowpipe pentru data ingestion
- Dezvoltarea Stored Procedures și UDFs
- Orchestrarea cu Tasks și Streams
- Implementarea data quality și governance

---

## 📖 **TEORIE - DATA ENGINEERING AVANSAT**

### **3.1 Snowpipe pentru Data Ingestion**

Snowpipe este serviciul nativ Snowflake pentru ingesting data în timp real sau batch.

#### **Ce este Snowpipe?**
- **Definiție**: Serviciu serverless pentru data ingestion
- **Caracteristici**:
  - Auto-scaling
  - Real-time processing
  - Cost optimization
  - Error handling automat

#### **Tipuri de Snowpipe:**
- **Standard Snowpipe**: Pentru date care nu necesită procesare imediată
- **Snowpipe Streaming**: Pentru date care necesită procesare în timp real

#### **Avantaje:**
- Nu necesită warehouse-uri active
- Procesare automată a fișierelor
- Retry automat pentru erori
- Monitoring și alerting integrat

---

### **3.2 Stored Procedures și UDFs**

#### **Stored Procedures**
- **Definiție**: Cod SQL/JavaScript/Java executat pe server
- **Use Cases**:
  - Data transformation
  - Business logic
  - Orchestration
  - Error handling

#### **User-Defined Functions (UDFs)**
- **Tipuri**:
  - **SQL UDFs**: Funcții în SQL pur
  - **JavaScript UDFs**: Funcții în JavaScript
  - **Java UDFs**: Funcții în Java
- **Avantaje**:
  - Reusability
  - Performance optimization
  - Business logic encapsulation

---

### **3.3 Tasks și Streams pentru Orchestration**

#### **Tasks**
- **Definiție**: Jobs programate care rulează automat
- **Caracteristici**:
  - Scheduling flexibil
  - Dependency management
  - Error handling
  - Monitoring

#### **Streams**
- **Definiție**: Change Data Capture (CDC) pentru tracking modificări
- **Use Cases**:
  - Data lineage
  - Incremental processing
  - Audit trails
  - Real-time analytics

---

### **3.4 Data Quality și Governance**

#### **Data Validation**
- **Tipuri**:
  - Schema validation
  - Business rule validation
  - Data type validation
  - Referential integrity

#### **Error Handling**
- **Strategii**:
  - Dead letter queues
  - Retry mechanisms
  - Error logging
  - Alerting

#### **Data Lineage**
- **Tracking**:
  - Source to target mapping
  - Transformation history
  - Impact analysis
  - Compliance reporting

---

## 🛠️ **EXERCIȚII PRACTICE**

### **EXERCIȚIUL 1: Implementarea Snowpipe**

#### **Pașii:**
1. **Creează un warehouse și o bază de date**
   ```sql
   USE WAREHOUSE MY_FIRST_WAREHOUSE;
   CREATE DATABASE IF NOT EXISTS PIPELINE_DEMO;
   USE DATABASE PIPELINE_DEMO;
   CREATE SCHEMA IF NOT EXISTS PIPELINE_SCHEMA;
   USE SCHEMA PIPELINE_SCHEMA;
   ```

2. **Creează un tabel pentru datele ingeste**
   ```sql
   CREATE TABLE customer_orders (
       order_id INTEGER,
       customer_id INTEGER,
       product_name STRING,
       quantity INTEGER,
       order_date DATE,
       total_amount DECIMAL(10,2),
       status STRING,
       loaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP()
   );
   ```

3. **Creează un file format pentru CSV**
   ```sql
   CREATE FILE FORMAT csv_format
   TYPE = 'CSV'
   FIELD_DELIMITER = ','
   SKIP_HEADER = 1
   NULL_IF = ('NULL', 'null')
   EMPTY_FIELD_AS_NULL = TRUE;
   ```

4. **Creează un stage pentru fișiere**
   ```sql
   CREATE STAGE customer_orders_stage
   FILE_FORMAT = csv_format;
   ```

5. **Creează Snowpipe**
   ```sql
   CREATE PIPE customer_orders_pipe
   AUTO_INGEST = TRUE
   AS
   COPY INTO customer_orders
   FROM @customer_orders_stage
   FILE_FORMAT = csv_format
   ON_ERROR = 'CONTINUE';
   ```

6. **Verifică status-ul pipe-ului**
   ```sql
   SHOW PIPES;
   SELECT * FROM customer_orders;
   ```

#### **Rezultatul așteptat:**
- Tabel creat pentru orders
- File format configurat
- Stage creat
- Snowpipe implementat
- Status verificat

---

### **EXERCIȚIUL 2: Stored Procedures**

#### **Pașii:**
1. **Creează un Stored Procedure pentru data transformation**
   ```sql
   CREATE OR REPLACE PROCEDURE transform_customer_data()
   RETURNS STRING
   LANGUAGE SQL
   AS
   $$
   DECLARE
       row_count INTEGER DEFAULT 0;
   BEGIN
       -- Creează un tabel temporar pentru datele transformate
       CREATE OR REPLACE TABLE customer_orders_transformed AS
       SELECT 
           order_id,
           customer_id,
           UPPER(product_name) as product_name_upper,
           quantity,
           order_date,
           total_amount,
           CASE 
               WHEN total_amount > 1000 THEN 'High Value'
               WHEN total_amount > 500 THEN 'Medium Value'
               ELSE 'Low Value'
           END as order_category,
           status,
           loaded_at
       FROM customer_orders;
       
       -- Numără înregistrările procesate
       SELECT COUNT(*) INTO :row_count FROM customer_orders_transformed;
       
       RETURN 'Transformation completed. Rows processed: ' || row_count;
   END;
   $$;
   ```

2. **Execută Stored Procedure-ul**
   ```sql
   CALL transform_customer_data();
   ```

3. **Verifică rezultatele**
   ```sql
   SELECT * FROM customer_orders_transformed LIMIT 10;
   ```

4. **Creează un Stored Procedure cu parametri**
   ```sql
   CREATE OR REPLACE PROCEDURE get_orders_by_status(order_status STRING)
   RETURNS TABLE (order_id INTEGER, customer_id INTEGER, total_amount DECIMAL(10,2))
   LANGUAGE SQL
   AS
   $$
   BEGIN
       RETURN TABLE (
           SELECT order_id, customer_id, total_amount
           FROM customer_orders
           WHERE status = order_status
       );
   END;
   $$;
   ```

5. **Testează Stored Procedure-ul cu parametri**
   ```sql
   CALL get_orders_by_status('completed');
   ```

#### **Rezultatul așteptat:**
- Stored Procedure creat pentru transformare
- Procedură executată cu succes
- Date transformate
- Procedură cu parametri creată și testată

---

### **EXERCIȚIUL 3: User-Defined Functions (UDFs)**

#### **Pașii:**
1. **Creează un SQL UDF**
   ```sql
   CREATE OR REPLACE FUNCTION calculate_discount(amount DECIMAL(10,2), discount_rate DECIMAL(3,2))
   RETURNS DECIMAL(10,2)
   AS
   $$
       SELECT amount * (1 - discount_rate)
   $$;
   ```

2. **Testează SQL UDF-ul**
   ```sql
   SELECT 
       total_amount,
       calculate_discount(total_amount, 0.10) as discounted_amount
   FROM customer_orders
   LIMIT 5;
   ```

3. **Creează un JavaScript UDF**
   ```sql
   CREATE OR REPLACE FUNCTION format_currency(amount FLOAT)
   RETURNS STRING
   LANGUAGE JAVASCRIPT
   AS
   $$
       return '$' + amount.toFixed(2);
   $$;
   ```

4. **Testează JavaScript UDF-ul**
   ```sql
   SELECT 
       total_amount,
       format_currency(total_amount) as formatted_amount
   FROM customer_orders
   LIMIT 5;
   ```

5. **Creează un UDF complex pentru business logic**
   ```sql
   CREATE OR REPLACE FUNCTION get_customer_segment(total_spent FLOAT, order_count INTEGER)
   RETURNS STRING
   LANGUAGE JAVASCRIPT
   AS
   $$
       if (total_spent >= 10000 && order_count >= 20) {
           return 'VIP';
       } else if (total_spent >= 5000 && order_count >= 10) {
           return 'Premium';
       } else if (total_spent >= 1000 && order_count >= 5) {
           return 'Regular';
       } else {
           return 'New';
       }
   $$;
   ```

6. **Testează UDF-ul complex**
   ```sql
   SELECT 
       customer_id,
       SUM(total_amount) as total_spent,
       COUNT(*) as order_count,
       get_customer_segment(SUM(total_amount), COUNT(*)) as customer_segment
   FROM customer_orders
   GROUP BY customer_id
   ORDER BY total_spent DESC;
   ```

#### **Rezultatul așteptat:**
- SQL UDF creat și testat
- JavaScript UDF creat și testat
- UDF complex pentru business logic
- Testarea tuturor funcțiilor

---

### **EXERCIȚIUL 4: Tasks și Orchestration**

#### **Pașii:**
1. **Creează un Task pentru data refresh**
   ```sql
   CREATE OR REPLACE TASK refresh_customer_summary
   WAREHOUSE = MY_FIRST_WAREHOUSE
   SCHEDULE = '1 MINUTE'
   AS
   CREATE OR REPLACE TABLE customer_summary AS
   SELECT 
       customer_id,
       COUNT(*) as total_orders,
       SUM(total_amount) as total_spent,
       AVG(total_amount) as avg_order_value,
       MAX(order_date) as last_order_date,
       CURRENT_TIMESTAMP() as last_updated
   FROM customer_orders
   GROUP BY customer_id;
   ```

2. **Activează Task-ul**
   ```sql
   ALTER TASK refresh_customer_summary RESUME;
   ```

3. **Verifică status-ul Task-ului**
   ```sql
   SHOW TASKS;
   SELECT * FROM customer_summary LIMIT 10;
   ```

4. **Creează un Task cu dependencies**
   ```sql
   -- Task pentru data validation
   CREATE OR REPLACE TASK validate_customer_data
   WAREHOUSE = MY_FIRST_WAREHOUSE
   AFTER refresh_customer_summary
   AS
   INSERT INTO data_quality_log (check_name, check_result, checked_at)
   SELECT 
       'Customer Data Completeness',
       CASE 
           WHEN COUNT(*) = COUNT(CUSTOMER_ID) THEN 'PASS'
           ELSE 'FAIL'
       END,
       CURRENT_TIMESTAMP()
   FROM customer_orders;
   ```

5. **Creează tabelul pentru logging**
   ```sql
   CREATE TABLE IF NOT EXISTS data_quality_log (
       log_id INTEGER AUTOINCREMENT,
       check_name STRING,
       check_result STRING,
       checked_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP()
   );
   ```

6. **Activează Task-ul cu dependency**
   ```sql
   ALTER TASK validate_customer_data RESUME;
   ```

#### **Rezultatul așteptat:**
- Task creat pentru refresh
- Task activat și rulat
- Task cu dependency creat
- Data quality logging implementat

---

### **EXERCIȚIUL 5: Streams și Change Data Capture**

#### **Pașii:**
1. **Creează un Stream pe tabelul customer_orders**
   ```sql
   CREATE STREAM customer_orders_stream ON TABLE customer_orders;
   ```

2. **Verifică Stream-ul**
   ```sql
   SHOW STREAMS;
   SELECT * FROM customer_orders_stream;
   ```

3. **Inserează date noi pentru a testa Stream-ul**
   ```sql
   INSERT INTO customer_orders VALUES
   (1001, 101, 'Laptop', 1, CURRENT_DATE(), 1299.99, 'pending', CURRENT_TIMESTAMP()),
   (1002, 102, 'Mouse', 2, CURRENT_DATE(), 59.98, 'pending', CURRENT_TIMESTAMP());
   ```

4. **Verifică Stream-ul pentru modificări**
   ```sql
   SELECT * FROM customer_orders_stream;
   ```

5. **Creează un Task care procesează Stream-ul**
   ```sql
   CREATE OR REPLACE TASK process_order_changes
   WAREHOUSE = MY_FIRST_WAREHOUSE
   SCHEDULE = '1 MINUTE'
   AS
   INSERT INTO order_processing_log (order_id, action, processed_at)
   SELECT 
       order_id,
       'INSERTED',
       CURRENT_TIMESTAMP()
   FROM customer_orders_stream
   WHERE metadata$action = 'INSERT';
   ```

6. **Creează tabelul pentru logging**
   ```sql
   CREATE TABLE IF NOT EXISTS order_processing_log (
       log_id INTEGER AUTOINCREMENT,
       order_id INTEGER,
       action STRING,
       processed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP()
   );
   ```

7. **Activează Task-ul**
   ```sql
   ALTER TASK process_order_changes RESUME;
   ```

#### **Rezultatul așteptat:**
- Stream creat pe tabel
- Modificări detectate
- Task pentru procesarea modificărilor
- Logging implementat

---

## 📊 **EXERCIȚIU AVANSAT: End-to-End Data Pipeline**

### **Scopul:**
Să construiești un pipeline complet de date cu toate componentele învățate.

#### **Pașii:**
1. **Creează arhitectura completă**
   ```sql
   -- 1. Tabel pentru raw data
   CREATE TABLE raw_sales_data (
       data VARIANT,
       file_name STRING,
       loaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP()
   );
   
   -- 2. Snowpipe pentru ingestion
   CREATE PIPE sales_data_pipe
   AUTO_INGEST = TRUE
   AS
   COPY INTO raw_sales_data
   FROM @customer_orders_stage
   FILE_FORMAT = csv_format
   ON_ERROR = 'CONTINUE';
   
   -- 3. Stored Procedure pentru transformation
   CREATE OR REPLACE PROCEDURE transform_sales_data()
   RETURNS STRING
   LANGUAGE SQL
   AS
   $$
   BEGIN
       -- Transformă datele
       CREATE OR REPLACE TABLE sales_transformed AS
       SELECT 
           data:order_id::INTEGER as order_id,
           data:customer_id::INTEGER as customer_id,
           data:product_name::STRING as product_name,
           data:quantity::INTEGER as quantity,
           data:total_amount::DECIMAL(10,2) as total_amount,
           data:status::STRING as status,
           loaded_at
       FROM raw_sales_data;
       
       RETURN 'Transformation completed successfully';
   END;
   $$;
   
   -- 4. Task pentru orchestration
   CREATE OR REPLACE TASK sales_pipeline_task
   WAREHOUSE = MY_FIRST_WAREHOUSE
   SCHEDULE = '5 MINUTES'
   AS
   CALL transform_sales_data();
   
   -- 5. Stream pentru monitoring
   CREATE STREAM sales_transformed_stream ON TABLE sales_transformed;
   ```

2. **Testează pipeline-ul complet**
   ```sql
   -- Activează task-ul
   ALTER TASK sales_pipeline_task RESUME;
   
   -- Verifică status-ul
   SHOW TASKS;
   SHOW PIPES;
   SHOW STREAMS;
   ```

---

## 🧹 **CLEANUP ȘI BEST PRACTICES**

### **Curățarea Resurselor:**
```sql
-- Suspendă task-urile
ALTER TASK refresh_customer_summary SUSPEND;
ALTER TASK validate_customer_data SUSPEND;
ALTER TASK process_order_changes SUSPEND;
ALTER TASK sales_pipeline_task SUSPEND;

-- Șterge task-urile
DROP TASK IF EXISTS refresh_customer_summary;
DROP TASK IF EXISTS validate_customer_data;
DROP TASK IF EXISTS process_order_changes;
DROP TASK IF EXISTS sales_pipeline_task;

-- Șterge stream-urile
DROP STREAM IF EXISTS customer_orders_stream;
DROP STREAM IF EXISTS sales_transformed_stream;

-- Șterge pipe-urile
DROP PIPE IF EXISTS customer_orders_pipe;
DROP PIPE IF EXISTS sales_data_pipe;

-- Șterge baza de date
DROP DATABASE IF EXISTS PIPELINE_DEMO;
```

### **Best Practices Învățate:**
1. **Snowpipe**
   - Folosește pentru ingestion automată
   - Configurează error handling corespunzător
   - Monitorizează performance-ul

2. **Stored Procedures**
   - Encapsulează business logic
   - Folosește parametri pentru flexibilitate
   - Implementează error handling

3. **UDFs**
   - Creează funcții reutilizabile
   - Optimizează pentru performance
   - Documentează logica de business

4. **Tasks**
   - Planifică task-urile eficient
   - Gestionează dependencies
   - Monitorizează execuția

5. **Streams**
   - Folosește pentru change tracking
   - Implementează incremental processing
   - Monitorizează data lineage

---

## ❓ **QUIZ FINAL**

**Quiz-ul pentru acest modul se află în fișierul separat: `quiz_uri_snowflake_bootcamp.md`**

**Recomandare**: Completează exercițiile practice și apoi testează-ți cunoștințele cu quiz-ul din fișierul dedicat.

---

## 📚 **RESURSE SUPLIMENTARE**

### **Documentație Oficială:**
- [Snowflake Snowpipe](https://docs.snowflake.com/en/user-guide/data-load-snowpipe-intro.html)
- [Stored Procedures](https://docs.snowflake.com/en/sql-reference/stored-procedures.html)
- [Tasks](https://docs.snowflake.com/en/user-guide/tasks-intro.html)

### **Video Tutorials:**
- Snowflake University: "Data Engineering with Snowflake"
- Snowflake Community: "Building Data Pipelines"

### **Practice Labs:**
- Snowflake Data Pipeline Lab
- Snowflake Stored Procedures Lab

---

## 🚀 **URMĂTORUL PAS**

**Modulul 4: Performance și Optimizare**
- Query performance optimization
- Clustering și partitioning
- Cost optimization și resource management

---

*Felicitări pentru completarea celui de-al treilea modul! Ai acum expertiza în data engineering avansat cu Snowflake.* 🎉
