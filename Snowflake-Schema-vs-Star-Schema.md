# Snowflake Schema vs Star Schema

![image](https://github.com/user-attachments/assets/2654b560-96fd-4717-9a60-d49e9fda9b76)


## 1. Star Schema

### Definition
The **Star Schema** organizes data into **fact tables** and **dimension tables**. It resembles a star, with the fact table at the center and dimension tables radiating outward.

### Characteristics
1. **Fact Table**:
   - Stores quantitative data (e.g., sales, profit).
   - Connected to dimension tables via foreign keys.

2. **Dimension Tables**:
   - Denormalized with descriptive attributes (e.g., Product Name, Category, Manufacturer).
   - Redundancy makes queries faster.

3. **Simplicity**:
   - Easy to understand and query.
   - Preferred for reporting and business intelligence.

### Example
- **Fact Table (Sales)**:
  | **Date Key** | **Product Key** | **Customer Key** | **Sales Amount** |
  |--------------|-----------------|------------------|------------------|
  | 20231201     | 101             | 1001            | 500              |

- **Dimension Table (Product)**:
  | **Product Key** | **Product Name** | **Category**   | **Manufacturer** |
  |------------------|------------------|----------------|------------------|
  | 101              | Laptop           | Electronics    | ABC Corp         |

### Advantages
1. **Performance**:
   - Faster query performance due to fewer joins.
2. **Simpler Queries**:
   - Easy for analysts to write SQL queries.
3. **Ease of Maintenance**:
   - Dimensions are simple to update.

### Disadvantages
1. **Redundancy**:
   - Denormalized tables lead to data duplication.
2. **Storage**:
   - Requires more storage space.
3. **Scalability**:
   - Inefficient with a large number of attributes or dimensions.

---

## 2. Snowflake Schema

### Definition
The **Snowflake Schema** extends the Star Schema by normalizing dimension tables into multiple related tables. This creates a hierarchical "snowflake" structure.

### Characteristics
1. **Fact Table**:
   - Stores quantitative data (similar to Star Schema).

2. **Dimension Tables**:
   - Normalized into smaller tables.
   - Hierarchical relationships (e.g., Category and Subcategory tables).

3. **Complex Structure**:
   - More complex due to additional joins.

### Example
- **Fact Table (Sales)**:
  | **Date Key** | **Product Key** | **Customer Key** | **Sales Amount** |
  |--------------|-----------------|------------------|------------------|
  | 20231201     | 101             | 1001            | 500              |

- **Dimension Table (Product)**:
  | **Product Key** | **Subcategory Key** |
  |------------------|---------------------|
  | 101              | 11                 |

- **Subcategory Table**:
  | **Subcategory Key** | **Category Key** | **Subcategory Name** |
  |---------------------|------------------|-----------------------|
  | 11                  | 1                | Laptops              |

- **Category Table**:
  | **Category Key** | **Category Name** |
  |------------------|------------------|
  | 1                | Electronics      |

### Advantages
1. **Storage Efficiency**:
   - Normalization reduces redundancy and saves space.
2. **Data Integrity**:
   - Reduced risk of data anomalies.
3. **Scalability**:
   - Handles large datasets with hierarchical dimensions.

### Disadvantages
1. **Query Complexity**:
   - Requires more joins, increasing complexity.
2. **Performance**:
   - Slower query execution compared to Star Schema.
3. **Learning Curve**:
   - More effort required to design and query effectively.

---

## 3. Differences Between Star Schema and Snowflake Schema

| **Aspect**            | **Star Schema**                              | **Snowflake Schema**                          |
|------------------------|----------------------------------------------|----------------------------------------------|
| **Structure**          | Denormalized, flat structure.               | Normalized, hierarchical structure.          |
| **Fact Table**         | Single central table.                       | Single central table.                        |
| **Dimension Tables**   | Denormalized (one table per dimension).     | Normalized into multiple related tables.     |
| **Joins**              | Fewer joins (simple).                       | More joins (complex).                        |
| **Query Performance**  | Faster query performance.                   | Slower query performance.                    |
| **Storage Efficiency** | Requires more storage (due to redundancy).  | Saves storage space (due to normalization).  |
| **Ease of Use**        | Easier to understand and query.             | More complex and harder to query.            |
| **Best For**           | Simpler, smaller datasets with fewer dimensions. | Complex datasets with hierarchical dimensions. |

---

## 4. When to Use Star Schema vs Snowflake Schema

| **Scenario**                         | **Star Schema**                  | **Snowflake Schema**             |
|--------------------------------------|----------------------------------|----------------------------------|
| **Data Size**                        | Smaller datasets.                | Large and complex datasets.      |
| **Query Performance**                | Prioritized.                     | Less critical.                   |
| **Storage Constraints**              | Not a concern.                   | Important to minimize storage.   |
| **Hierarchy in Dimensions**          | Not required.                    | Required (e.g., Country > State).|
| **Ease of Understanding**            | Important for analysts.          | Handled by experienced DBAs.     |

---

## 5. Real-Life Example

### Star Schema for Retail
- **Fact Table**: `Sales`
- **Dimension Tables**:
  - Product (Product Key, Name, Category, Manufacturer)
  - Customer (Customer Key, Name, Location)
  - Store (Store Key, Name, Location)

### Snowflake Schema for Retail
- **Fact Table**: `Sales`
- **Dimension Tables**:
  - Product
    - Subcategory
    - Category
  - Customer
    - City
    - State
  - Store
    - Region
    - Country

---

## 6. Summary of Advantages

| **Advantage**            | **Star Schema**                           | **Snowflake Schema**                     |
|--------------------------|-------------------------------------------|-----------------------------------------|
| **Performance**          | Better for faster querying.              | Better for complex, normalized datasets.|
| **Storage**              | Uses more storage.                       | Saves storage space.                    |
| **Ease of Maintenance**  | Simple to manage.                        | More effort required for updates.       |
| **Data Integrity**        | Higher redundancy risks.                 | Improved due to normalization.          |

