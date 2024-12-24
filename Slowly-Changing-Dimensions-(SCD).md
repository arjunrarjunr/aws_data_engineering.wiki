# Slowly Changing Dimensions (SCD)

## Definition
A **Slowly Changing Dimension (SCD)** is a concept in data warehousing used to manage and track changes in dimension data over time. Dimensions are descriptive attributes (e.g., Customer, Product, Location) used to provide context to facts in a fact table. Since these attributes may change over time, SCD techniques help manage such changes effectively while preserving historical data.

---

## Types of Slowly Changing Dimensions

### 1. **Type 0 (Fixed Dimensions)**
- **Description**: No changes are tracked or stored. The dimension remains fixed, and historical data is not updated.
- **Use Case**: Rarely used, applicable for data that should never change (e.g., ISO country codes).

#### Example
| **Customer ID** | **Name**  | **City**  |
|------------------|-----------|-----------|
| 1                | John Doe  | New York  |

If John's city changes, the data remains the same.

---

### 2. **Type 1 (Overwrite)**
- **Description**: The old value is overwritten with the new value, and no history is maintained.
- **Use Case**: Suitable for data where history is irrelevant (e.g., correcting spelling errors).

#### Example
| **Customer ID** | **Name**  | **City**    |
|------------------|-----------|-------------|
| 1                | John Doe  | New York    |

- **Change**: John moves to Los Angeles.
- **Result**: 
  | **Customer ID** | **Name**  | **City**       |
  |------------------|-----------|----------------|
  | 1                | John Doe  | Los Angeles    |

---

### 3. **Type 2 (Track History)**
- **Description**: Maintains a history of changes by creating a new row for each change. Old data is preserved, and each row is differentiated using flags or effective dates.
- **Use Case**: Useful for tracking historical changes (e.g., customer address changes).

#### Example
| **Customer ID** | **Name**  | **City**    | **Start Date** | **End Date**  |
|------------------|-----------|-------------|----------------|---------------|
| 1                | John Doe  | New York    | 2020-01-01     | 2023-05-01    |
| 1                | John Doe  | Los Angeles | 2023-05-02     | NULL          |

---

### 4. **Type 3 (Add Column)**
- **Description**: Maintains limited history by adding a column to store the old value while updating the current value.
- **Use Case**: Useful when only the most recent change needs to be tracked.

#### Example
| **Customer ID** | **Name**  | **Current City** | **Previous City** |
|------------------|-----------|------------------|--------------------|
| 1                | John Doe  | Los Angeles      | New York           |

---

### 5. **Type 4 (History Table)**
- **Description**: Tracks changes by storing the current data in the main table and historical data in a separate history table.
- **Use Case**: Efficient for large datasets where full history is needed but shouldn't clutter the main table.

#### Example
- **Main Table**:
  | **Customer ID** | **Name**  | **City**       |
  |------------------|-----------|----------------|
  | 1                | John Doe  | Los Angeles    |

- **History Table**:
  | **Customer ID** | **Name**  | **City**    | **Start Date** | **End Date**  |
  |------------------|-----------|-------------|----------------|---------------|
  | 1                | John Doe  | New York    | 2020-01-01     | 2023-05-01    |

---

### 6. **Type 6 (Hybrid: Type 1 + Type 2 + Type 3)**
- **Description**: Combines elements of Types 1, 2, and 3 by maintaining a history of changes (Type 2), keeping a column for previous values (Type 3), and updating the current row with new values (Type 1).
- **Use Case**: Useful when detailed tracking and flexibility are required.

#### Example
| **Customer ID** | **Name**  | **Current City** | **Previous City** | **Start Date** | **End Date**  |
|------------------|-----------|------------------|--------------------|----------------|---------------|
| 1                | John Doe  | Los Angeles      | New York           | 2023-05-02     | NULL          |

---

## Comparison of SCD Types

| **Type**    | **Tracks History** | **Data Redundancy** | **Complexity** | **Use Case**                      |
|-------------|--------------------|---------------------|----------------|------------------------------------|
| **Type 0**  | No                 | No                  | Low            | Static data that never changes.    |
| **Type 1**  | No                 | No                  | Low            | Overwrite irrelevant changes.      |
| **Type 2**  | Yes (full)         | High                | Medium         | Complete historical tracking.      |
| **Type 3**  | Limited (1 change) | Medium              | Low            | Recent change tracking.            |
| **Type 4**  | Yes (separate)     | Medium              | High           | Large datasets with history tables.|
| **Type 6**  | Yes (detailed)     | High                | High           | Advanced use cases needing flexibility. |

---

## Choosing the Right SCD Type

| **Criteria**                          | **Recommended Type**              |
|---------------------------------------|------------------------------------|
| **History is not important**          | Type 1 or Type 0                  |
| **Full history tracking is needed**   | Type 2 or Type 4                  |
| **Limited history tracking**          | Type 3                            |
| **Minimize impact on main table**     | Type 4                            |
| **Detailed and flexible tracking**    | Type 6                            |

---

## Summary
SCD types offer flexibility in managing changing dimension data in a data warehouse. By choosing the appropriate SCD type based on the requirements, businesses can ensure efficient storage, maintain data integrity, and enable effective historical analysis.
