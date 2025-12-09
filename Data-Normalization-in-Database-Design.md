# Data Normalization in Database Design

Normalization is a process in database design that involves organizing the attributes and tables of a database to minimize redundancy and dependency. The primary goal of normalization is to divide large tables into smaller, manageable ones and ensure the relationships between them are logical and efficient. There are several **normal forms** (NF) that are used to achieve different levels of normalization, each with its own set of rules.

## Types of Normalization (Normal Forms)

1. **First Normal Form (1NF)**
2. **Second Normal Form (2NF)**
3. **Third Normal Form (3NF)**
4. **Boyce-Codd Normal Form (BCNF)**
5. **Fourth Normal Form (4NF)**
6. **Fifth Normal Form (5NF)**
7. **Domain-Key Normal Form (DKNF)**

Let's explain each normal form in detail:

---

### 1. **First Normal Form (1NF)**

#### Definition:
A table is in **First Normal Form** (1NF) if it meets the following criteria:
- All columns contain atomic (indivisible) values.
- Each column contains values of a single type.
- Each column contains only one value per row.
- Each row must be unique.

#### Example:

**Before 1NF:**

| StudentID | StudentName  | Courses                      |
|-----------|--------------|------------------------------|
| 1         | John Doe     | Math, Physics                |
| 2         | Jane Smith   | Chemistry, Biology, Math     |

**After 1NF:**

| StudentID | StudentName  | Course        |
|-----------|--------------|---------------|
| 1         | John Doe     | Math          |
| 1         | John Doe     | Physics       |
| 2         | Jane Smith   | Chemistry     |
| 2         | Jane Smith   | Biology       |
| 2         | Jane Smith   | Math          |

#### Explanation:
- In 1NF, we eliminate multi-valued attributes (e.g., the "Courses" column that had multiple values in one cell).
- Each row now represents a single piece of information (a student enrolled in one course).

---

### 2. **Second Normal Form (2NF)**

#### Definition:
A table is in **Second Normal Form** (2NF) if:
- It is already in **First Normal Form** (1NF).
- All non-key attributes are fully functionally dependent on the **primary key** (i.e., there is no partial dependency).

#### Example:

**Before 2NF:**

| StudentID | Course       | Instructor  | InstructorPhone |
|-----------|--------------|-------------|-----------------|
| 1         | Math         | Dr. Brown   | 123-456-7890    |
| 1         | Physics      | Dr. Green   | 234-567-8901    |
| 2         | Chemistry    | Dr. White   | 345-678-9012    |

In this table, the non-key attribute "InstructorPhone" depends only on "Instructor," not the whole primary key ("StudentID" + "Course"). This is a **partial dependency**.

**After 2NF:**
- Separate the "Instructor" and "InstructorPhone" into a new table, so there’s no partial dependency.

#### Tables:
1. **Student_Course**

| StudentID | Course      | Instructor  |
|-----------|-------------|-------------|
| 1         | Math        | Dr. Brown   |
| 1         | Physics     | Dr. Green   |
| 2         | Chemistry   | Dr. White   |

2. **Instructor**

| Instructor  | InstructorPhone |
|-------------|-----------------|
| Dr. Brown   | 123-456-7890    |
| Dr. Green   | 234-567-8901    |
| Dr. White   | 345-678-9012    |

#### Explanation:
- By removing partial dependencies, we now have a table where each non-key attribute depends fully on the entire primary key.
  
---

### 3. **Third Normal Form (3NF)**

#### Definition:
A table is in **Third Normal Form** (3NF) if:
- It is already in **Second Normal Form** (2NF).
- No transitive dependencies exist (i.e., non-key attributes depend on other non-key attributes).

#### Example:

**Before 3NF:**

| StudentID | StudentName  | Major       | MajorAdvisor  |
|-----------|--------------|-------------|---------------|
| 1         | John Doe     | Physics     | Dr. Brown     |
| 2         | Jane Smith   | Chemistry   | Dr. Green     |

Here, "MajorAdvisor" depends on "Major," which is a non-key attribute, creating a **transitive dependency**.

**After 3NF:**
- Separate the "Major" and "MajorAdvisor" into a new table to eliminate transitive dependencies.

#### Tables:
1. **Student**

| StudentID | StudentName | Major       |
|-----------|-------------|-------------|
| 1         | John Doe    | Physics     |
| 2         | Jane Smith  | Chemistry   |

2. **Major_Advisor**

| Major      | MajorAdvisor |
|------------|--------------|
| Physics    | Dr. Brown    |
| Chemistry  | Dr. Green    |

#### Explanation:
- Now, "MajorAdvisor" is dependent only on "Major," and "Student" no longer contains transitive dependencies.

---

### 4. **Boyce-Codd Normal Form (BCNF)**

#### Definition:
A table is in **Boyce-Codd Normal Form** (BCNF) if:
- It is already in **Third Normal Form** (3NF).
- Every determinant (an attribute or set of attributes that can uniquely identify another attribute) is a candidate key.

#### Example:

**Before BCNF:**

| CourseID | Instructor   | TimeSlot  |
|----------|--------------|-----------|
| CS101    | Dr. Brown    | 9 AM      |
| CS102    | Dr. Green    | 10 AM     |
| CS101    | Dr. Brown    | 11 AM     |

In this case, "Instructor" is not a candidate key, but it determines "TimeSlot." This is a violation of BCNF because "Instructor" is not a key.

**After BCNF:**
- Separate the "Instructor" and "TimeSlot" into a new table.

#### Tables:
1. **Course**

| CourseID | Instructor   |
|----------|--------------|
| CS101    | Dr. Brown    |
| CS102    | Dr. Green    |

2. **Course_Schedule**

| CourseID | TimeSlot |
|----------|----------|
| CS101    | 9 AM     |
| CS101    | 11 AM    |
| CS102    | 10 AM    |

#### Explanation:
- Now, every determinant is a candidate key, and the table is in BCNF.

---

### 5. **Fourth Normal Form (4NF)**

#### Definition:
A table is in **Fourth Normal Form** (4NF) if:
- It is already in **Boyce-Codd Normal Form** (BCNF).
- Multi-valued dependencies (MVD) are absent. MVD occurs when one attribute determines two or more independent attributes.

#### Example:

**Before 4NF:**

| StudentID | Course      | Hobby       |
|-----------|-------------|-------------|
| 1         | Math        | Reading     |
| 1         | Physics     | Writing     |
| 2         | Chemistry   | Painting    |

Here, "StudentID" determines both "Course" and "Hobby," creating a multi-valued dependency.

**After 4NF:**
- Separate the hobbies into a different table to eliminate MVD.

#### Tables:
1. **Student_Course**

| StudentID | Course      |
|-----------|-------------|
| 1         | Math        |
| 1         | Physics     |
| 2         | Chemistry   |

2. **Student_Hobby**

| StudentID | Hobby       |
|-----------|-------------|
| 1         | Reading     |
| 1         | Writing     |
| 2         | Painting    |

#### Explanation:
- Now, we have removed the multi-valued dependency by creating two separate tables.

---

### 6. **Fifth Normal Form (5NF)**

#### Definition:
A table is in **Fifth Normal Form** (5NF) if:
- It is already in **Fourth Normal Form** (4NF).
- It cannot be decomposed into smaller tables without losing information (i.e., no join dependency).

5NF usually deals with complex relationships, especially in scenarios with facts that require decomposition into separate tables for efficient representation.

---

### 7. **Domain-Key Normal Form (DKNF)**

#### Definition:
A table is in **Domain-Key Normal Form** (DKNF) if:
- It is free from all kinds of anomalies (including functional dependencies, join dependencies, etc.).
- Every constraint on the data is a logical consequence of the domain constraints and the key constraints.

DKNF is the highest level of normalization but is rarely used in practice, as achieving it can be impractical.

---

### Summary of Normal Forms:

| Normal Form | Requirements                                                                 |
|-------------|-------------------------------------------------------------------------------|
| **1NF**     | Every record is unique, Every cell contains a single value.                        |
| **2NF**     | Every non-candidate-key attribute must depend on the whole candidate key (no partial dependencies).|
| **3NF**     | There are no transitive functional dependencies (non-key attributes depend on other non-key attributes). |
| **BCNF**    | Every non-trivial functional dependency is itself a key.                                  |
| **4NF**     | Every non-trivial functional and multivalued functional dependency begins with a superkey.                     |
| **5NF**     | Tables can not be decomposed further without loss of data.                         |
| **DKNF**    | Domain constraints do not exist in any table. |
| **6NF**     | Every table contains a primary key and, at most, one attribute.                         |

Normalization helps in creating efficient, scalable databases that minimize redundancy, update anomalies, and ensure data integrity.
