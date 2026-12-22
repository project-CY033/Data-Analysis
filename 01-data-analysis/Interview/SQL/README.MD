# Q2
<details>

<summary>Q1</summary>

---

*SQL INTERVIEW SERIES: PART 2*

*1. What is the ORDER BY clause in SQL?*

The ORDER BY clause is used to sort records in ascending or descending order.

- ASC: Sorts data in ascending order (default).
- DESC: Sorts data in descending order.

*Example:*

```
SELECT *
FROM Employees
ORDER BY Salary DESC;
```

This query displays employees from highest salary to lowest salary.

*2. What is the GROUP BY clause in SQL?*

The GROUP BY clause is used to group rows that have the same values in specified columns.

It is commonly used with aggregate functions.

*Example:*

```
SELECT Department, COUNT(*)
FROM Employees
GROUP BY Department;
```

This query counts the number of employees in each department.

*3. What are aggregate functions in SQL?*

Aggregate functions perform calculations on multiple rows and return a single result.

Common aggregate functions:

- COUNT(): Counts records.
- SUM(): Calculates the total.
- AVG(): Calculates the average.
- MIN(): Returns the minimum value.
- MAX(): Returns the maximum value.

*Example:*

```
SELECT AVG(Salary)
FROM Employees;
```

This query calculates the average salary of all employees.

*4. What is the difference between WHERE and HAVING?*

*WHERE:*
- Filters individual rows before grouping.
- Cannot directly filter results using aggregate functions.

*HAVING:*
- Filters groups after GROUP BY.
- Can be used with aggregate functions.

*Example:*

```
SELECT Department, AVG(Salary)
FROM Employees
GROUP BY Department
HAVING AVG(Salary) > 50000;
```

This query displays departments where the average salary is greater than 50,000.

*5. What is DISTINCT in SQL?*

The DISTINCT keyword is used to retrieve only unique values by eliminating duplicate rows from the result.

*Example:*

```
SELECT DISTINCT Department
FROM Employees;
```

This query returns each department only once.

*6. What are SQL constraints?*

Constraints are rules applied to table columns to maintain data accuracy and integrity.

Common SQL constraints:

- NOT NULL: Prevents NULL values.
- UNIQUE: Ensures values are unique.
- PRIMARY KEY: Uniquely identifies each record.
- FOREIGN KEY: Maintains relationships between tables.
- CHECK: Ensures values satisfy a condition.
- DEFAULT: Assigns a default value when one is not provided.

*7. What is NULL in SQL?*

NULL represents missing or unknown information in a database.

It is not the same as zero or an empty string.

To check NULL values, use IS NULL or IS NOT NULL.

*Example:*

```
SELECT *
FROM Employees
WHERE Salary IS NULL;
```

This query returns employees whose salary is NULL.

*8. What is the LIKE operator in SQL?*

The LIKE operator is used to search for a specified pattern in a column.

Common wildcards:

- % : Represents zero or more characters.
- _ : Represents exactly one character.

*Example:*

```
SELECT *
FROM Employees
WHERE Name LIKE 'A%';
```

This query returns employees whose names start with A.

*9. What is the IN operator in SQL?*

The IN operator is used to check whether a value matches any value in a specified list.

*Example:*

```
SELECT *
FROM Employees
WHERE Department IN ('IT', 'HR', 'Finance');
```

This query returns employees working in IT, HR, or Finance departments.

*10. What is the BETWEEN operator in SQL?*

The BETWEEN operator is used to filter values within a specified range, including both boundary values.

*Example:*

```
SELECT *
FROM Employees
WHERE Salary BETWEEN 30000 AND 60000;
```

This query returns employees whose salary is between 30,000 and 60,000, including both limits.


</details>

---

# Q3
<details>

<summary>Q3</summary>

---


</details>

---

