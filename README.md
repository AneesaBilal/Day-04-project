# Day 04 – Supabase SQL Editor: Users Table

Task Overview

This project demonstrates the use of the Supabase SQL Editor to create a database table and insert sample data. A `users` table was created using SQL, and five dummy records were successfully inserted. The Table Editor was then used to verify that the data was stored correctly.

---

Objectives

- Create a new Supabase project.
- Use the SQL Editor to create a `users` table.
- Insert five dummy records into the table.
- Verify the inserted data using the Table Editor.

---

Technologies Used

- Supabase
- PostgreSQL
- SQL Editor

---

Screenshots

## Screenshot 1 – Supabase SQL Editor

![Supabase SQL Editor](screenshots/sql-editor.png)

### Description

This screenshot shows the **Supabase SQL Editor** containing the SQL script used to create the `users` table and insert five dummy records. The query includes a `CREATE TABLE` statement defining the table structure and an `INSERT INTO` statement that adds sample user data. The **Results** panel displays the message **"Success. No rows returned"**, confirming that the SQL script executed successfully.

**Purpose**

To demonstrate the successful execution of SQL commands for creating a table and inserting data into the database.

---

## Screenshot 2 – Supabase Table Editor

![Supabase Table Editor](screenshots/users-table.png)

### Description

This screenshot displays the **Supabase Table Editor**, showing the `users` table under the public schema. The table contains five records with the columns **id**, **full_name**, **email**, **age**, and **city**. The displayed data confirms that all dummy records were inserted correctly.

**Purpose**

To verify that the `users` table was created successfully and that all five records were stored in the database.

---

SQL Script Used

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name TEXT NOT NULL,
    email TEXT UNIQUE NOT NULL,
    age INT,
    city TEXT
);

INSERT INTO users (full_name, email, age, city)
VALUES
('Aneesa Bilal', 'aneesa@example.com', 20, 'Multan'),
('Ali Khan', 'ali@example.com', 22, 'Lahore'),
('Sara Ahmed', 'sara@example.com', 21, 'Islamabad'),
('Usman Malik', 'usman@example.com', 24, 'Karachi'),
('Fatima Noor', 'fatima@example.com', 19, 'Faisalabad');
```

---

Learning Outcomes

After completing this task, I learned how to:

- Use the Supabase SQL Editor to execute SQL queries.
- Create a database table using PostgreSQL.
- Define primary keys and data types.
- Insert multiple records using a single SQL statement.
- Verify database records using the Supabase Table Editor.

---

Conclusion

This task successfully demonstrated the creation of a `users` table and the insertion of five dummy records using the Supabase SQL Editor. The Table Editor confirmed that the database operations were executed successfully, providing practical experience with SQL and database management in Supabase.

