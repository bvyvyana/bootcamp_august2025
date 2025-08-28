# 📚 MODULUL 1: FUNDAMENTELE SNOWFLAKE
## Documentație Detaliată cu Exerciții Practice

---

## 🎯 **OBIECTIVELE MODULULUI**
- Înțelegerea arhitecturii Snowflake
- Stăpânirea conceptelor fundamentale
- Crearea primelor obiecte în Snowflake
- Management-ul warehouse-urilor

---

## 📖 **TEORIE - ARHITECTURA SNOWFLAKE**

### **1.1 Multi-Cluster Shared Data Architecture**

Snowflake folosește o arhitectură unică cu trei straturi separate:

#### **Storage Layer (S3-compatible)**
- **Ce este**: Stratul de stocare persistent
- **Caracteristici**: 
  - Scalabil automat
  - Redundant geografic
  - Compatibil cu S3
- **Avantaje**: Costuri reduse, scalabilitate infinită

#### **Compute Layer (Virtual Warehouses)**
- **Ce este**: Clustere de compute pentru procesarea query-urilor
- **Caracteristici**:
  - Independente de storage
  - Scalabile on-demand
  - Auto-suspend când nu sunt folosite
- **Tipuri**: X-Small, Small, Medium, Large, X-Large, 2X-Large, 3X-Large, 4X-Large

#### **Cloud Services Layer**
- **Ce este**: Servicii de coordonare și management
- **Funcții**:
  - Authentication
  - Metadata management
  - Query optimization
  - Transaction management

---

### **1.2 Concepte Cheie Snowflake**

#### **Virtual Warehouses**
- **Definiție**: Clustere de compute pentru procesarea query-urilor
- **Scaling**: 
  - **Scale Up**: Mărirea dimensiunii warehouse-ului
  - **Scale Out**: Mărirea numărului de clustere
- **Auto-suspend**: Warehouse-ul se oprește automat când nu este folosit
- **Auto-resume**: Se pornește automat când este nevoie

#### **Databases, Schemas, Tables**
- **Database**: Container de nivel înalt pentru obiecte
- **Schema**: Container pentru obiecte (tabele, views, etc.)
- **Table**: Structura de date principală

#### **Stages și File Formats**
- **Stage**: Locația unde sunt stocate fișierele pentru loading
- **File Formats**: JSON, CSV, Parquet, XML, etc.

#### **Time Travel și Fail-safe**
- **Time Travel**: Accesul la versiuni anterioare ale datelor (până la 90 de zile)
- **Fail-safe**: Backup automat pentru 7 zile

---

## 🛠️ **EXERCIȚII PRACTICE**

### **EXERCIȚIUL 1: Crearea unui Trial Account Snowflake**

#### **Pașii:**
1. **Accesează Snowflake.com**
   - Mergi la [snowflake.com](https://snowflake.com)
   - Click pe "Start for Free"

2. **Completează formularul**
   - Email: folosește email-ul tău
   - Password: creează un password puternic
   - Account name: alege un nume unic (ex: `yourname_trial`)

3. **Selectează Cloud Provider**
   - AWS (recomandat pentru începători)
   - Region: Europa (Frankfurt sau Londra)

4. **Verifică email-ul**
   - Click pe link-ul de verificare
   - Setează security questions

#### **Rezultatul așteptat:**
- Acces la Snowflake Console
- URL-ul contului tău (ex: `https://yourname_trial.snowflakecomputing.com`)

---

### **EXERCIȚIUL 2: Prima Conectare la Snowflake**

#### **Pașii:**
1. **Accesează Snowflake Console**
   - Folosește URL-ul contului tău
   - Login cu credențialele

2. **Explorează interfața**
   - **Databases**: secțiunea pentru baze de date
   - **Warehouses**: secțiunea pentru warehouse-uri
   - **Worksheets**: pentru rularea query-urilor SQL

3. **Creează primul warehouse**
   - Click pe "Warehouses" în meniul din stânga
   - Click pe "Create"
   - Nume: `MY_FIRST_WAREHOUSE`
   - Size: `X-Small`
   - Auto-suspend: `1 minute`
   - Click "Create"

#### **Rezultatul așteptat:**
- Warehouse creat cu succes
- Status: "Suspended" (oprit pentru a economisi costuri)

---

### **EXERCIȚIUL 3: Crearea Primei Baze de Date și Schema**

#### **Pașii:**
1. **Creează o bază de date**
   ```sql
   CREATE DATABASE MY_FIRST_DATABASE;
   ```

2. **Creează o schemă**
   ```sql
   USE DATABASE MY_FIRST_DATABASE;
   CREATE SCHEMA MY_FIRST_SCHEMA;
   ```

3. **Creează primul tabel**
   ```sql
   USE SCHEMA MY_FIRST_SCHEMA;
   
   CREATE TABLE employees (
       employee_id INTEGER PRIMARY KEY,
       first_name VARCHAR(50),
       last_name VARCHAR(50),
       email VARCHAR(100),
       hire_date DATE,
       salary DECIMAL(10,2)
   );
   ```

4. **Inserează date de test**
   ```sql
   INSERT INTO employees VALUES
   (1, 'John', 'Doe', 'john.doe@company.com', '2023-01-15', 50000.00),
   (2, 'Jane', 'Smith', 'jane.smith@company.com', '2023-02-20', 55000.00),
   (3, 'Bob', 'Johnson', 'bob.johnson@company.com', '2023-03-10', 48000.00);
   ```

#### **Rezultatul așteptat:**
- Bază de date creată
- Schema creată
- Tabel cu 3 înregistrări

---

### **EXERCIȚIUL 4: Management-ul Warehouse-urilor**

#### **Pașii:**
1. **Activează warehouse-ul**
   ```sql
   USE WAREHOUSE MY_FIRST_WAREHOUSE;
   ```

2. **Verifică status-ul**
   ```sql
   SHOW WAREHOUSES;
   ```

3. **Testează un query simplu**
   ```sql
   SELECT * FROM employees;
   ```

4. **Suspendă warehouse-ul manual**
   ```sql
   ALTER WAREHOUSE MY_FIRST_WAREHOUSE SUSPEND;
   ```

5. **Verifică din nou status-ul**
   ```sql
   SHOW WAREHOUSES;
   ```

#### **Rezultatul așteptat:**
- Warehouse activat pentru query
- Query executat cu succes
- Warehouse suspendat manual

---

### **EXERCIȚIUL 5: Explorarea Time Travel**

#### **Pașii:**
1. **Activează warehouse-ul**
   ```sql
   USE WAREHOUSE MY_FIRST_WAREHOUSE;
   ```

2. **Verifică timestamp-ul curent**
   ```sql
   SELECT CURRENT_TIMESTAMP();
   ```

3. **Modifică o înregistrare**
   ```sql
   UPDATE employees 
   SET salary = 52000.00 
   WHERE employee_id = 1;
   ```

4. **Verifică Time Travel**
   ```sql
   SELECT * FROM employees AT(TIMESTAMP => '2024-01-01 00:00:00'::TIMESTAMP);
   ```

5. **Restore la versiunea anterioară**
   ```sql
   CREATE TABLE employees_restored AS
   SELECT * FROM employees AT(TIMESTAMP => '2024-01-01 00:00:00'::TIMESTAMP);
   ```

#### **Rezultatul așeptat:**
- Înregistrare modificată
- Acces la versiunea anterioară prin Time Travel
- Tabel nou cu versiunea restaurată

---

## 📊 **EXERCIȚIU AVANSAT: Analiza Performanței**

### **Scopul:**
Să înțelegi cum funcționează warehouse-urile și să optimizezi performanța.

#### **Pașii:**
1. **Creează un warehouse mai mare**
   ```sql
   CREATE WAREHOUSE PERFORMANCE_TEST 
   WAREHOUSE_SIZE = 'Large'
   AUTO_SUSPEND = 1;
   ```

2. **Generează date de test**
   ```sql
   CREATE TABLE performance_test AS
   SELECT 
       SEQ4() as id,
       RANDOM() as value1,
       RANDOM() as value2,
       CURRENT_TIMESTAMP() as created_at
   FROM TABLE(GENERATOR(ROWCOUNT => 1000000));
   ```

3. **Testează performanța cu warehouse-uri diferite**
   ```sql
   -- Test cu X-Small
   USE WAREHOUSE MY_FIRST_WAREHOUSE;
   SELECT COUNT(*) FROM performance_test;
   
   -- Test cu Large
   USE WAREHOUSE PERFORMANCE_TEST;
   SELECT COUNT(*) FROM performance_test;
   ```

4. **Compară timpii de execuție**
   - Notează timpul pentru fiecare query
   - Analizează diferențele de performanță

---

## 🧹 **CLEANUP ȘI BEST PRACTICES**

### **Curățarea Resurselor:**
```sql
-- Șterge tabelele de test
DROP TABLE IF EXISTS employees;
DROP TABLE IF EXISTS employees_restored;
DROP TABLE IF EXISTS performance_test;

-- Șterge warehouse-urile de test
DROP WAREHOUSE IF EXISTS PERFORMANCE_TEST;

-- Șterge baza de date de test
DROP DATABASE IF EXISTS MY_FIRST_DATABASE;
```

### **Best Practices Învățate:**
1. **Warehouse Management**
   - Folosește X-Small pentru testare
   - Activează auto-suspend pentru economii
   - Scale up doar când este necesar

2. **Organizarea Obiectelor**
   - Grupează obiectele în schemas logice
   - Folosește naming conventions consistente
   - Documentează structura bazei de date

3. **Cost Optimization**
   - Suspendă warehouse-urile când nu sunt folosite
   - Monitorizează utilizarea resurselor
   - Folosește warehouse-uri potrivite pentru task-uri

---

## ❓ **QUIZ FINAL**

**Quiz-ul pentru acest modul se află în fișierul separat: `quiz_uri_snowflake_bootcamp.md`**

**Recomandare**: Completează exercițiile practice și apoi testează-ți cunoștințele cu quiz-ul din fișierul dedicat.

---

## 📚 **RESURSE SUPLIMENTARE**

### **Documentație Oficială:**
- [Snowflake Architecture](https://docs.snowflake.com/en/user-guide/intro-key-concepts.html)
- [Virtual Warehouses](https://docs.snowflake.com/en/user-guide/warehouses.html)
- [Time Travel](https://docs.snowflake.com/en/user-guide/data-time-travel.html)

### **Video Tutorials:**
- Snowflake University: "Getting Started with Snowflake"
- Snowflake Community: "Architecture Deep Dive"

### **Practice Labs:**
- Snowflake Hands-on Labs
- Snowflake Community Challenges

---

## 🚀 **URMĂTORUL PAS**

**Modulul 2: SQL Avansat în Snowflake**
- Snowflake-specific SQL features
- Semi-structured data (JSON, XML)
- External Tables și Materialized Views

---

*Felicitări pentru completarea primului modul! Ai acum o bază solidă în arhitectura și conceptele fundamentale Snowflake.* 🎉
