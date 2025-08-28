# ❓ QUIZ-URI SNOWFLAKE BOOTCAMP
## Toate Quiz-urile Organizate pe Module

---

## 📚 **MODULUL 1: FUNDAMENTELE SNOWFLAKE**

### **Quiz Final - 5 Întrebări**

#### **Întrebarea 1:**
**Ce reprezintă "Multi-Cluster Shared Data Architecture" în Snowflake?**
- A) O arhitectură cu un singur cluster pentru toate operațiile
- B) O arhitectură cu trei straturi separate: Storage, Compute și Cloud Services
- C) O arhitectură bazată pe Hadoop
- D) O arhitectură doar pentru cloud computing

**Răspuns corect: B**

---

#### **Întrebarea 2:**
**Ce se întâmplă când un Virtual Warehouse este setat pe "Auto-suspend"?**
- A) Se șterge automat după o perioadă
- B) Se oprește automat când nu este folosit și se pornește când este nevoie
- C) Se mărește automat în funcție de load
- D) Se mută automat între regiuni

**Răspuns corect: B**

---

#### **Întrebarea 3:**
**Care este diferența între "Scale Up" și "Scale Out" pentru warehouse-uri?**
- A) Scale Up = mărirea dimensiunii, Scale Out = mărirea numărului de clustere
- B) Scale Up = mărirea numărului de clustere, Scale Out = mărirea dimensiunii
- C) Nu există diferență, sunt același lucru
- D) Scale Up = pentru storage, Scale Out = pentru compute

**Răspuns corect: A**

---

#### **Întrebarea 4:**
**Câte zile de Time Travel oferă Snowflake în mod implicit?**
- A) 7 zile
- B) 30 zile
- C) 90 zile
- D) 365 zile

**Răspuns corect: C**

---

#### **Întrebarea 5:**
**Ce se întâmplă cu datele când ștergi un tabel în Snowflake?**
- A) Sunt șterse definitiv și nu pot fi recuperate
- B) Sunt păstrate în Time Travel pentru 90 de zile
- C) Sunt mutate automat în Fail-safe
- D) Sunt comprimate și arhivate

**Răspuns corect: B**

---

### **🎯 Rezultatele Quiz-ului Modul 1:**
- **5/5**: Excelent! Ai înțeles perfect conceptele fundamentale
- **4/5**: Foarte bine! Ai o înțelegere solidă
- **3/5**: Bine! Ai înțeles majoritatea conceptelor
- **2/5**: Necesită mai multă practică
- **1/5**: Revizuiește materialul și refă exercițiile

---

---

## 📚 **MODULUL 2: SQL AVANSAT ÎN SNOWFLAKE**

### **Quiz Final - 5 Întrebări**

#### **Întrebarea 1:**
**Ce tip de date folosești în Snowflake pentru a stoca JSON?**
- A) STRING
- B) VARIANT
- C) OBJECT
- D) JSON

**Răspuns corect: B**

---

#### **Întrebarea 2:**
**Cum accesezi o valoare din JSON în Snowflake?**
- A) Folosind dot notation (ex: column:key)
- B) Folosind bracket notation (ex: column[key])
- C) Folosind JSON_EXTRACT function
- D) Folosind PARSE_JSON function

**Răspuns corect: A**

---

#### **Întrebarea 3:**
**Ce este un Materialized View în Snowflake?**
- A) Un view care se actualizează automat
- B) Un view care stochează rezultatele pre-compute
- C) Un view care este securizat
- D) Un view care poate fi modificat

**Răspuns corect: B**

---

#### **Întrebarea 4:**
**Ce tip de Stage folosești pentru a accesa date din S3?**
- A) Internal Stage
- B) External Stage
- C) User Stage
- D) Table Stage

**Răspuns corect: B**

---

#### **Întrebarea 5:**
**Ce funcție folosești pentru a verifica dacă un array conține o valoare în Snowflake?**
- A) ARRAY_CONTAINS
- B) ARRAY_HAS
- C) ARRAY_INCLUDES
- D) ARRAY_FIND

**Răspuns corect: A**

---

### **🎯 Rezultatele Quiz-ului Modul 2:**
- **5/5**: Excelent! Ai stăpânit perfect features-urile SQL Snowflake
- **4/5**: Foarte bine! Ai o înțelegere solidă
- **3/5**: Bine! Ai înțeles majoritatea conceptelor
- **2/5**: Necesită mai multă practică cu JSON și views
- **1/5**: Revizuiește materialul și refă exercițiile

---

---

## 📚 **MODULUL 3: DATA ENGINEERING ÎN SNOWFLAKE**

### **Quiz Final - 5 Întrebări**

#### **Întrebarea 1:**
**Ce este Snowpipe în Snowflake?**
- A) Un tip de warehouse
- B) Un serviciu serverless pentru data ingestion
- C) Un tip de tabel
- D) Un tip de view

**Răspuns corect: B**

---

#### **Întrebarea 2:**
**Ce limbaj poți folosi pentru Stored Procedures în Snowflake?**
- A) Doar SQL
- B) Doar JavaScript
- C) SQL, JavaScript și Java
- D) Doar Python

**Răspuns corect: C**

---

#### **Întrebarea 3:**
**Ce este un Stream în Snowflake?**
- A) Un tip de warehouse
- B) Un mecanism de Change Data Capture (CDC)
- C) Un tip de tabel
- D) Un tip de view

**Răspuns corect: B**

---

#### **Întrebarea 4:**
**Ce tip de UDF poți crea în Snowflake?**
- A) Doar SQL UDFs
- B) Doar JavaScript UDFs
- C) SQL, JavaScript și Java UDFs
- D) Doar Python UDFs

**Răspuns corect: C**

---

#### **Întrebarea 5:**
**Ce se întâmplă când un Task eșuează în Snowflake?**
- A) Se șterge automat
- B) Se oprește definitiv
- C) Poate fi configurat să retry automat
- D) Se mută la alt warehouse

**Răspuns corect: C**

---

### **🎯 Rezultatele Quiz-ului Modul 3:**
- **5/5**: Excelent! Ai stăpânit perfect data engineering în Snowflake
- **4/5**: Foarte bine! Ai o înțelegere solidă
- **3/5**: Bine! Ai înțeles majoritatea conceptelor
- **2/5**: Necesită mai multă practică cu pipelines
- **1/5**: Revizuiește materialul și refă exercițiile

---

---

## 📊 **QUIZ COMPLET BOOTCAMP - 15 ÎNTREBĂRI**

### **Scopul:**
Să testezi cunoștințele complete din toate modulele într-un singur quiz.

### **Instrucțiuni:**
- Răspunde la toate cele 15 întrebări
- Nu folosi resurse externe
- Notează-ți răspunsurile
- Verifică răspunsurile la final

---

### **Întrebări Modul 1 (1-5):**

1. **Ce reprezintă "Multi-Cluster Shared Data Architecture" în Snowflake?**
   - A) O arhitectură cu un singur cluster pentru toate operațiile
   - B) O arhitectură cu trei straturi separate: Storage, Compute și Cloud Services
   - C) O arhitectură bazată pe Hadoop
   - D) O arhitectură doar pentru cloud computing

2. **Ce se întâmplă când un Virtual Warehouse este setat pe "Auto-suspend"?**
   - A) Se șterge automat după o perioadă
   - B) Se oprește automat când nu este folosit și se pornește când este nevoie
   - C) Se mărește automat în funcție de load
   - D) Se mută automat între regiuni

3. **Care este diferența între "Scale Up" și "Scale Out" pentru warehouse-uri?**
   - A) Scale Up = mărirea dimensiunii, Scale Out = mărirea numărului de clustere
   - B) Scale Up = mărirea numărului de clustere, Scale Out = mărirea dimensiunii
   - C) Nu există diferență, sunt același lucru
   - D) Scale Up = pentru storage, Scale Out = pentru compute

4. **Câte zile de Time Travel oferă Snowflake în mod implicit?**
   - A) 7 zile
   - B) 30 zile
   - C) 90 zile
   - D) 365 zile

5. **Ce se întâmplă cu datele când ștergi un tabel în Snowflake?**
   - A) Sunt șterse definitiv și nu pot fi recuperate
   - B) Sunt păstrate în Time Travel pentru 90 de zile
   - C) Sunt mutate automat în Fail-safe
   - D) Sunt comprimate și arhivate

---

### **Întrebări Modul 2 (6-10):**

6. **Ce tip de date folosești în Snowflake pentru a stoca JSON?**
   - A) STRING
   - B) VARIANT
   - C) OBJECT
   - D) JSON

7. **Cum accesezi o valoare din JSON în Snowflake?**
   - A) Folosind dot notation (ex: column:key)
   - B) Folosind bracket notation (ex: column[key])
   - C) Folosind JSON_EXTRACT function
   - D) Folosind PARSE_JSON function

8. **Ce este un Materialized View în Snowflake?**
   - A) Un view care se actualizează automat
   - B) Un view care stochează rezultatele pre-compute
   - C) Un view care este securizat
   - D) Un view care poate fi modificat

9. **Ce tip de Stage folosești pentru a accesa date din S3?**
   - A) Internal Stage
   - B) External Stage
   - C) User Stage
   - D) Table Stage

10. **Ce funcție folosești pentru a verifica dacă un array conține o valoare în Snowflake?**
    - A) ARRAY_CONTAINS
    - B) ARRAY_HAS
    - C) ARRAY_INCLUDES
    - D) ARRAY_FIND

---

### **Întrebări Modul 3 (11-15):**

11. **Ce este Snowpipe în Snowflake?**
    - A) Un tip de warehouse
    - B) Un serviciu serverless pentru data ingestion
    - C) Un tip de tabel
    - D) Un tip de view

12. **Ce limbaj poți folosi pentru Stored Procedures în Snowflake?**
    - A) Doar SQL
    - B) Doar JavaScript
    - C) SQL, JavaScript și Java
    - D) Doar Python

13. **Ce este un Stream în Snowflake?**
    - A) Un tip de warehouse
    - B) Un mecanism de Change Data Capture (CDC)
    - C) Un tip de tabel
    - D) Un tip de view

14. **Ce tip de UDF poți crea în Snowflake?**
    - A) Doar SQL UDFs
    - B) Doar JavaScript UDFs
    - C) SQL, JavaScript și Java UDFs
    - D) Doar Python UDFs

15. **Ce se întâmplă când un Task eșuează în Snowflake?**
    - A) Se șterge automat
    - B) Se oprește definitiv
    - C) Poate fi configurat să retry automat
    - D) Se mută la alt warehouse

---

## 🎯 **RĂSPUNSURILE CORECTE - QUIZ COMPLET**

### **Răspunsuri Modul 1:**
1. **B** - O arhitectură cu trei straturi separate: Storage, Compute și Cloud Services
2. **B** - Se oprește automat când nu este folosit și se pornește când este nevoie
3. **A** - Scale Up = mărirea dimensiunii, Scale Out = mărirea numărului de clustere
4. **C** - 90 zile
5. **B** - Sunt păstrate în Time Travel pentru 90 de zile

### **Răspunsuri Modul 2:**
6. **B** - VARIANT
7. **A** - Folosind dot notation (ex: column:key)
8. **B** - Un view care stochează rezultatele pre-compute
9. **B** - External Stage
10. **A** - ARRAY_CONTAINS

### **Răspunsuri Modul 3:**
11. **B** - Un serviciu serverless pentru data ingestion
12. **C** - SQL, JavaScript și Java
13. **B** - Un mecanism de Change Data Capture (CDC)
14. **C** - SQL, JavaScript și Java UDFs
15. **C** - Poate fi configurat să retry automat

---

## 📊 **EVALUAREA FINALĂ - QUIZ COMPLET**

### **Scorul tău:**
- **15/15**: 🏆 **EXCELENT!** Ești expert în Snowflake!
- **13-14/15**: 🥇 **FOARTE BINE!** Ai o înțelegere excelentă
- **11-12/15**: 🥈 **BINE!** Ai o înțelegere solidă
- **9-10/15**: 🥉 **SATISFĂCĂTOR!** Ai înțeles majoritatea conceptelor
- **7-8/15**: ⚠️ **NEVOIE DE ÎMBUNĂTĂȚIRE!** Revizuiește modulele cu scor scăzut
- **6 sau mai puțin**: 🔄 **REVIZUIRE NECESARĂ!** Refă exercițiile practice

---

## 💡 **TIPS PENTRU ÎMBUNĂTĂȚIREA SCORULUI**

### **Dacă ai scor scăzut în Modulul 1:**
- Revizuiește arhitectura Snowflake
- Practică cu warehouse management
- Înțelege conceptele de scaling

### **Dacă ai scor scăzut în Modulul 2:**
- Exersează cu JSON data
- Practică External Tables
- Înțelege Materialized Views

### **Dacă ai scor scăzut în Modulul 3:**
- Implementează Snowpipe
- Creează Stored Procedures
- Exersează cu Tasks și Streams

---

## 🚀 **URMĂTORII PAȘI**

### **După completarea quiz-ului:**
1. **Analizează-ți răspunsurile greșite**
2. **Revizuiește modulele cu scor scăzut**
3. **Refă exercițiile practice**
4. **Pregătește-te pentru următoarele module**

### **Modulele următoare:**
- **Modulul 4**: Performance și Optimizare
- **Modulul 5**: Integrare cu Big Data Tools
- **Modulul 6**: Security și Compliance
- **Modulul 7**: Features Avansate
- **Modulul 8**: Proiect Final

---

*Acest quiz este conceput să testeze înțelegerea ta completă din primele trei module. Folosește-l pentru a identifica zonele care necesită mai multă atenție și practică.* 🎯
