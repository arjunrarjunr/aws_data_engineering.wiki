# Fact Table vs Dimension Table

## 1. Fact Table

### Definition
- A fact table stores **quantitative data** related to business processes. It represents the measurable metrics or facts of a system, such as sales, revenue, or profit.
- Fact tables act as the central hub in a star or snowflake schema, containing foreign keys to connect to related dimension tables.

![image](https://github.com/user-attachments/assets/e02f6295-9de6-47ae-bfba-4a11b96ae7b1)


### Key Characteristics
1. **Contains Measures**:
   - Stores measurable metrics (e.g., sales amount, units sold, profit margin).
   - These metrics are often aggregated for reporting and analysis.
2. **Foreign Keys**:
   - Uses **foreign keys** to reference **dimension tables**, creating relationships.
3. **Granularity**:
   - Represents the level of detail in the data (e.g., daily, hourly, or transactional).
4. **High Volume**:
   - Typically contains a large number of rows due to detailed records.
5. **Rare Updates**:
   - Primarily **append-only**; new data is added, while existing records are rarely updated.

### Types of Fact Tables
1. **Transaction Fact Table**:
   - Records individual transactions (e.g., a sale or purchase).
   - Example: `Sales Fact Table` with fields like `Transaction ID`, `Sales Amount`, and `Date Key`.
2. **Snapshot Fact Table**:
   - Captures data at a specific point in time (e.g., daily account balances).
3. **Aggregated Fact Table**:
   - Stores pre-aggregated data (e.g., monthly sales totals) to improve query performance.

### Example
| **Date Key** | **Product Key** | **Customer Key** | **Sales Amount** | **Quantity Sold** |
|--------------|-----------------|------------------|------------------|-------------------|
| 20231201     | 101             | 1001            | 500              | 2                 |
| 20231202     | 102             | 1002            | 300              | 1                 |

---

## 2. Dimension Table

### Definition
- A dimension table provides **descriptive attributes** or context for the facts in a fact table. It defines the **who**, **what**, **when**, **where**, and **how** of a business event.
- Used to **filter**, **group**, and **label** data for analysis.

### Key Characteristics
1. **Descriptive Data**:
   - Stores textual or categorical information (e.g., product name, customer location).
2. **Primary Key**:
   - Has a **primary key** to link with fact tables.
3. **Smaller Size**:
   - Smaller than fact tables as it holds less granular data.
4. **Slowly Changing Dimensions (SCD)**:
   - Dimensions can change over time, requiring strategies to manage changes (e.g., maintaining historical data).
5. **Denormalized**:
   - Often denormalized to improve query performance in analytical systems.

### Example
#### **Product Dimension Table**
| **Product Key** | **Product Name** | **Category**   | **Manufacturer** |
|------------------|------------------|----------------|------------------|
| 101              | Laptop           | Electronics    | ABC Corp         |
| 102              | Smartphone       | Electronics    | XYZ Inc          |

#### **Customer Dimension Table**
| **Customer Key** | **Name**      | **City**    | **State**   |
|-------------------|---------------|-------------|-------------|
| 1001             | John Doe      | New York    | NY          |
| 1002             | Jane Smith    | Los Angeles | CA          |

---

## 3. Differences Between Fact and Dimension Tables

| **Aspect**          | **Fact Table**                                     | **Dimension Table**                                   |
|----------------------|---------------------------------------------------|------------------------------------------------------|
| **Purpose**          | Stores measurable, quantitative data (metrics).   | Stores descriptive, categorical data (attributes).   |
| **Content**          | Contains facts like sales, revenue, or quantities.| Contains details like product names, customer cities.|
| **Keys**             | Includes **foreign keys** to dimension tables.    | Includes **primary keys** to join with fact tables.  |
| **Size**             | Usually **large** due to detailed records.        | Smaller in size compared to fact tables.            |
| **Granularity**      | High granularity (e.g., transaction-level data).  | Low granularity (e.g., categories or entities).     |
| **Update Frequency** | Rarely updated (append-only).                     | Frequently updated (e.g., to reflect name changes). |
| **Examples**         | Sales Amount, Quantity Sold, Profit.              | Product Name, Customer Location, Store Region.      |

---

## 4. Relationship Between Fact and Dimension Tables
- **Fact tables** and **dimension tables** are connected through **foreign key-primary key relationships**.
- **Example**: In a star schema for sales analysis:
  - The **Fact Table** contains `Sales Amount` and references dimension tables.
  - The **Dimension Tables** provide details such as `Product Name` (from Product Dimension) or `Customer City` (from Customer Dimension).

---

## 5. Real-Life Example in a Retail Context

### Fact Table (Sales Fact Table)
| **Date Key** | **Store Key** | **Product Key** | **Customer Key** | **Sales Amount** | **Units Sold** |
|--------------|---------------|-----------------|------------------|------------------|----------------|
| 20231201     | 1             | 101             | 1001            | 200              | 2              |
| 20231202     | 2             | 102             | 1002            | 500              | 5              |

### Dimension Tables

#### Store Dimension Table
| **Store Key** | **Store Name** | **Location**  |
|---------------|----------------|---------------|
| 1             | Downtown Store | New York, NY  |
| 2             | Suburban Store | Los Angeles, CA |

#### Product Dimension Table
| **Product Key** | **Product Name** | **Category**   | **Manufacturer** |
|------------------|------------------|----------------|------------------|
| 101              | Laptop           | Electronics    | ABC Corp         |
| 102              | Smartphone       | Electronics    | XYZ Inc          |

#### Customer Dimension Table
| **Customer Key** | **Customer Name** | **City**        | **State** |
|-------------------|-------------------|-----------------|-----------|
| 1001             | John Doe          | New York        | NY        |
| 1002             | Jane Smith        | Los Angeles     | CA        |




