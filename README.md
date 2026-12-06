# Experiment 3: DML Commands

## AIM
To study and implement DML (Data Manipulation Language) commands.

## THEORY

### 1. INSERT INTO
Used to add records into a relation.

**Single Row:**
```sql
INSERT INTO table_name (field_1, field_2)
VALUES (value_1, value_2);
```

**Multiple Rows (Oracle):**
```sql
INSERT ALL
INTO table_name VALUES (value_1, value_2)
INTO table_name VALUES (value_3, value_4)
SELECT * FROM dual;
```

**Insert from Another Table:**
```sql
INSERT INTO table_name
SELECT * FROM other_table
WHERE condition;
```

### 2. UPDATE
Used to modify records in a relation.

**Syntax:**
```sql
UPDATE table_name
SET column1 = value1, column2 = value2
WHERE condition;
```

### 3. DELETE
Used to delete records from a relation.

**Delete All Rows:**
```sql
DELETE FROM table_name;
```

**Delete Specific Rows:**
```sql
DELETE FROM table_name
WHERE condition;
```

### 4. SELECT
Used to retrieve records from a table.

**Syntax:**
```sql
SELECT column1, column2
FROM table_name
WHERE condition;
```

---

## QUESTION 1

**Create a STUDENT table and insert a single student record using the INSERT INTO command.**

**SQL Code:**
```sql
CREATE TABLE STUDENT (
    student_id NUMBER(5) PRIMARY KEY,
    student_name VARCHAR2(30),
    department VARCHAR2(20),
    age NUMBER(2),
    marks NUMBER(5,2)
);

INSERT INTO STUDENT
VALUES (101, 'Tameema', 'BME', 19, 92);

SELECT * FROM STUDENT;
```

**Output:**
```text
Table created.
1 row inserted.

STUDENT_ID  STUDENT_NAME  DEPARTMENT  AGE  MARKS
-------------------------------------------------
101         Tameema       BME         19   92
```

---

## QUESTION 2

**Insert multiple student records into the STUDENT table using the INSERT ALL command.**

**SQL Code:**
```sql
INSERT ALL
INTO STUDENT VALUES (102, 'Ayesha', 'ECE', 20, 85)
INTO STUDENT VALUES (103, 'Rahul', 'CSE', 21, 88)
INTO STUDENT VALUES (104, 'Priya', 'BME', 19, 95)
INTO STUDENT VALUES (105, 'Arun', 'EEE', 20, 78)
SELECT * FROM dual;

SELECT * FROM STUDENT;
```

**Output:**
```text
4 rows inserted.

STUDENT_ID  STUDENT_NAME  DEPARTMENT  AGE  MARKS
-------------------------------------------------
101         Tameema       BME         19   92
102         Ayesha        ECE         20   85
103         Rahul         CSE         21   88
104         Priya         BME         19   95
105         Arun          EEE         20   78
```

---

## QUESTION 3

**Display all the records from the STUDENT table using the SELECT command.**

**SQL Code:**
```sql
SELECT * FROM STUDENT;
```

**Output:**
```text
STUDENT_ID  STUDENT_NAME  DEPARTMENT  AGE  MARKS
-------------------------------------------------
101         Tameema       BME         19   92
102         Ayesha        ECE         20   85
103         Rahul         CSE         21   88
104         Priya         BME         19   95
105         Arun          EEE         20   78
```

---

## QUESTION 4

**Display the names and marks of students who scored more than 85 marks.**

**SQL Code:**
```sql
SELECT STUDENT_NAME, MARKS
FROM STUDENT
WHERE MARKS > 85;
```

**Output:**
```text
STUDENT_NAME  MARKS
--------------------
Tameema       92
Rahul         88
Priya         95
```

---

## QUESTION 5

**Update the marks of the student whose student ID is 102 to 90.**

**SQL Code:**
```sql
UPDATE STUDENT
SET MARKS = 90
WHERE STUDENT_ID = 102;

SELECT * FROM STUDENT
WHERE STUDENT_ID = 102;
```

**Output:**
```text
1 row updated.

STUDENT_ID  STUDENT_NAME  DEPARTMENT  AGE  MARKS
-------------------------------------------------
102         Ayesha        ECE         20   90
```

---

## QUESTION 6

**Update the department of the student Rahul from CSE to BME.**

**SQL Code:**
```sql
UPDATE STUDENT
SET DEPARTMENT = 'BME'
WHERE STUDENT_NAME = 'Rahul';

SELECT STUDENT_ID, STUDENT_NAME, DEPARTMENT
FROM STUDENT
WHERE STUDENT_NAME = 'Rahul';
```

**Output:**
```text
1 row updated.

STUDENT_ID  STUDENT_NAME  DEPARTMENT
-------------------------------------
103         Rahul         BME
```

---

## QUESTION 7

**Display the details of students whose marks are between 80 and 95 using the BETWEEN operator.**

**SQL Code:**
```sql
SELECT * FROM STUDENT
WHERE MARKS BETWEEN 80 AND 95;
```

**Output:**
```text
STUDENT_ID  STUDENT_NAME  DEPARTMENT  AGE  MARKS
-------------------------------------------------
101         Tameema       BME         19   92
102         Ayesha        ECE         20   90
103         Rahul         BME         21   88
104         Priya         BME         19   95
```

---

## QUESTION 8

**Display the student records belonging to the BME department using the IN operator.**

**SQL Code:**
```sql
SELECT * FROM STUDENT
WHERE DEPARTMENT IN ('BME', 'ECE');
```

**Output:**
```text
STUDENT_ID  STUDENT_NAME  DEPARTMENT  AGE  MARKS
-------------------------------------------------
101         Tameema       BME         19   92
102         Ayesha        ECE         20   90
103         Rahul         BME         21   88
104         Priya         BME         19   95
```

---

## QUESTION 9

**Delete the record of the student whose student ID is 105 using the DELETE command.**

**SQL Code:**
```sql
DELETE FROM STUDENT
WHERE STUDENT_ID = 105;

SELECT * FROM STUDENT;
```

**Output:**
```text
1 row deleted.

STUDENT_ID  STUDENT_NAME  DEPARTMENT  AGE  MARKS
-------------------------------------------------
101         Tameema       BME         19   92
102         Ayesha        ECE         20   90
103         Rahul         BME         21   88
104         Priya         BME         19   95
```

---

## QUESTION 10

**Create a STUDENT_BACKUP table and insert records from the STUDENT table using INSERT INTO SELECT.**

**SQL Code:**
```sql
CREATE TABLE STUDENT_BACKUP (
    student_id NUMBER(5),
    student_name VARCHAR2(30),
    department VARCHAR2(20),
    age NUMBER(2),
    marks NUMBER(5,2)
);

INSERT INTO STUDENT_BACKUP
SELECT * FROM STUDENT;

SELECT * FROM STUDENT_BACKUP;
```

**Output:**
```text
Table created.
4 rows inserted.

STUDENT_ID  STUDENT_NAME  DEPARTMENT  AGE  MARKS
-------------------------------------------------
101         Tameema       BME         19   92
102         Ayesha        ECE         20   90
103         Rahul         BME         21   88
104         Priya         BME         19   95
```

---

## RESULT

Thus, the SQL queries to implement DML commands such as INSERT, UPDATE, DELETE and SELECT were executed successfully.
