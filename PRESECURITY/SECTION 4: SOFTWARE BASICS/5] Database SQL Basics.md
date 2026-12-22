# **Database SQL Basics**

## **Task 1: Introduction**

### **1. What is Data?**

**Data** refers to raw facts and information that can be stored, processed, and used.

Examples:

- Customer names
- Order details
- Product prices
- Transaction records
- Employee information

**Example:** A café records the time, drink name, and price of every customer order.

### **2. Why Do We Need Databases?**

When a business grows, storing information in simple files becomes difficult because:

- Searching for information takes more time.
- Managing large amounts of data becomes confusing.
- Updating and organizing records becomes difficult.

A **database** solves these problems by storing information in a structured format, making it easier to search, retrieve, and manage.

### **3. What is a Database?**

A **database** is an organized collection of data stored electronically so that information can be easily accessed, managed, and updated.

**Example:** A café database can store customer orders, drink names, prices, and order times.

### **4. What is SQL?**

**SQL (Structured Query Language)** is a language used to communicate with relational databases.

It is used to:

- Retrieve data.
- Insert new records.
- Update existing records.
- Delete records.
- Manage database information.

### **5. Basic Database Structure**

| Term       | Meaning                                                |
| ---------- | ------------------------------------------------------ |
| **Table**  | Stores related data in rows and columns.               |
| **Row**    | Represents one complete record.                        |
| **Column** | Represents a particular category or attribute of data. |

**Example: Café Orders Table**
<img width="768" height="498" alt="image" src="https://github.com/user-attachments/assets/5b23b5f2-0fd8-409c-8da2-713049c0d16c" />

- Table: Café Orders
- Row: One individual order.
- Column: Time, Drink, Price.

### **6. Learning Objectives**

By completing this room, you will learn to:

1. Understand what data is and why it matters.
2. Explain databases and their purpose.
3. Understand SQL and its uses.
4. Identify tables, rows, and columns.
5. Write basic SQL queries to retrieve information.

------------------
# **Task 2: Understanding Tables, Rows, and Columns**

## **1. How Data Is Stored in a Table**

Using the café example:
<img width="757" height="506" alt="image" src="https://github.com/user-attachments/assets/dbc43776-78f9-46a5-bfdf-4ac190c3d3ee" />

- Each **column** stores one type of information, such as drink, price, or time.
- Each **row** represents one complete café order.
- If 10 drinks are sold, the table contains 10 rows.
- If one order is deleted, only that row is removed. Other records remain unchanged.

## **2. Understanding SQL Queries**

A **query** is a request made to a database to retrieve specific information.

Examples of questions a café owner can ask:

- Show all orders.
- Show only coffee orders.
- Show the cheapest drink.

SQL allows the computer to find the requested information instead of manually checking every record.

**Important:** A retrieval query only displays the requested data; it does not modify the stored records.
<img width="1562" height="192" alt="image" src="https://github.com/user-attachments/assets/6b3c0263-08c0-4496-b558-84c942f975ff" />

-------------------------
# **Task 3: Writing Your First SQL Query**

## **1. Café SQL Database Tables**

The database contains two tables:

| Table    | Columns                        |
| -------- | ------------------------------ |
| `Orders` | `id`, `drink`, `price`, `time` |
| `Menu`   | `drink`, `price`               |

-------------------------
## **2. SELECT and FROM – Display Data**

# **Display all columns:**

```
SELECT * FROM Orders;
```
<img width="832" height="702" alt="image" src="https://github.com/user-attachments/assets/631dfb1c-54c8-48cf-82b9-4b120f3dea22" />

- `SELECT`: Specifies what data to retrieve.
- `*`: Selects all columns.
- `FROM`: Specifies the table.

# **Display specific columns:**

<img width="843" height="752" alt="image" src="https://github.com/user-attachments/assets/bda6cd8b-aeaf-4d8d-a6e5-9ea90e1b9566" />

Displays only the `drink` and `price` columns.

----------------
## **3. WHERE – Filter Data**

Filters records based on a condition.

```
SELECT * FROM Orders WHERE drink = 'Coffee';
```
<img width="852" height="707" alt="image" src="https://github.com/user-attachments/assets/79d1ca45-c1c5-4479-b45b-6b3e56f50226" />

Displays only orders where the drink is Coffee.

## **View available menu items:**

```
SELECT * FROM Menu;
```
<img width="1277" height="883" alt="image" src="https://github.com/user-attachments/assets/0e4fabc7-e412-484a-9689-0a8cd818c427" />

-----------------------------
## **4. ORDER BY – Sort Data**

Sorts query results using a specified column.

**Ascending order (lowest to highest):**

```
SELECT * FROM Orders ORDER BY price;
```
<img width="850" height="721" alt="image" src="https://github.com/user-attachments/assets/2da930f2-a6bf-4d1e-940c-4cd880af1cc2" />

**Descending order (highest to lowest):**

```
SELECT * FROM Orders ORDER BY price DESC;
```
<img width="838" height="690" alt="image" src="https://github.com/user-attachments/assets/c83212ab-f6f6-4752-8fc5-aea2bdc5b0ae" />

--------------------------------
## **5. Combining WHERE and ORDER BY**

We can combine filtering and sorting in one query.

```
SELECT * FROM Orders WHERE drink = 'Coffee' ORDER BY price DESC;
```
<img width="842" height="688" alt="image" src="https://github.com/user-attachments/assets/e579e550-eb2f-4a7b-95c9-1360f02c7995" />

**Explanation:**

1. `SELECT *`: Retrieve all columns.
2. `FROM Orders`: Use the Orders table.
3. `WHERE drink = 'Coffee'`: Show only coffee orders.
4. `ORDER BY price DESC`: Sort those orders from highest to lowest price.

------------------------------------
## **6. SQL Commands Practised**

| SQL Keyword | Purpose                    |
| ----------- | -------------------------- |
| `SELECT`    | Choose columns to display. |
| `FROM`      | Specify the table.         |
| `WHERE`     | Filter records.            |
| `ORDER BY`  | Sort results.              |
| `ASC`       | Sort lowest to highest.    |
| `DESC`      | Sort highest to lowest.    |

--------------------------
## TASK 3: WRITING YOUR FIRST SQL QUERY PRACTICAL 
# Q1)

<img width="1573" height="188" alt="image" src="https://github.com/user-attachments/assets/9d1dbf00-8968-4dbf-aa40-e5f1a50d20bc" />
<img width="1052" height="912" alt="Screenshot 2026-12-23 003401" src="https://github.com/user-attachments/assets/5f921cd9-1708-490c-8c79-62354e94dd95" />

------------------------
# Q2)

<img width="1573" height="125" alt="image" src="https://github.com/user-attachments/assets/0ed1b289-8e84-4852-b3c9-7441f09e1993" />
<img width="1050" height="903" alt="Screenshot 2026-12-23 003456" src="https://github.com/user-attachments/assets/6f936a61-e5be-4525-851a-911b2df2e088" />

-------------------------
# Q3)

<img width="1567" height="137" alt="image" src="https://github.com/user-attachments/assets/d5cdb0dc-dac2-4c39-a14f-305db1f1d286" />
<img width="1050" height="907" alt="Screenshot 2026-12-23 003608" src="https://github.com/user-attachments/assets/f826005c-d985-4100-bd23-02a623734062" />

---------------

# **Task 4: Conclusion**

## **1. Skills Learned**

- Understanding database structure.
- Identifying tables, rows, and columns.
- Writing basic SQL queries.
- Retrieving, filtering, and sorting database records.
- Understanding how databases return query results.

## **2. SQL Commands Revision**

| SQL Command | Purpose                               |
| ----------- | ------------------------------------- |
| `SELECT`    | Selects data to display.              |
| `FROM`      | Specifies the source table.           |
| `WHERE`     | Filters records based on a condition. |
| `ORDER BY`  | Sorts query results.                  |
