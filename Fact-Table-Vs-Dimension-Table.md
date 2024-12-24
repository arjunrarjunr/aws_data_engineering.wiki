# Fact Table vs Dimension Table

| **Aspect**         | **Fact Table**                                          | **Dimension Table**                                      |
|---------------------|---------------------------------------------------------|---------------------------------------------------------|
| **Definition**      | Contains quantitative data (metrics) for analysis.      | Contains descriptive data (attributes) providing context. |
| **Purpose**         | Stores measurable values for business processes.        | Provides detailed information to describe facts.         |
| **Data Type**       | Numerical values (e.g., sales amount, quantity sold).   | Textual or categorical data (e.g., product name, region).|
| **Keys**            | Includes **foreign keys** referencing dimension tables. | Includes **primary keys** to link with fact tables.      |
| **Size**            | Typically **large** due to detailed records.            | Smaller in size compared to fact tables.                |
| **Granularity**     | Represents transactions or events (high granularity).   | Describes entities (e.g., customers, products).          |
| **Updates**         | grows as new transactions occur.        | Rarely updated; Updated when entity details change (e.g., customer address). |
| **Examples**        | Sales amount, profit, units sold.                       | Customer name, product category, store location.         |
| **Usage**           | Used for aggregations and calculations.                 | Used for filtering, grouping, and labeling.             |
| **Schema Role**     | Central table in star/snowflake schema.                 | Surrounding tables in star/snowflake schema.            |

## Example Tables

### Fact Table (Sales)
| Date Key  | Product Key | Customer Key | Sales Amount | Quantity Sold |
|-----------|-------------|--------------|--------------|---------------|
| 20231201  | 101         | 1001         | 500          | 2             |

### Dimension Table (Product)
| Product Key | Product Name | Category   | Manufacturer |
|-------------|--------------|------------|--------------|
| 101         | Laptop       | Electronics| ABC Corp     |
