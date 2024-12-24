# ERD (Entity-Relationship Diagram)

An **Entity-Relationship Diagram (ERD)** is a visual representation of the structure of a database, designed to illustrate the relationships between different entities within a system. ERDs are essential tools for database design and help in organizing the data to ensure that all components are logically connected.

## Key Components of an ERD

### 1. Entities
Entities represent objects or concepts that have data stored about them. They can be physical objects, concepts, or events in the system.  
Entities are typically represented as **rectangles**.  
Example: "Customer," "Order," "Product."

### 2. Attributes
Attributes are characteristics or properties that describe an entity.  
Attributes are usually shown as **ellipses** attached to the entity rectangle.  
Example: For a "Customer" entity, attributes might include "Customer ID," "Name," "Email."

### 3. Primary Key
A primary key is a unique identifier for an entity. It ensures that each instance of an entity can be uniquely identified.  
Typically, the primary key is underlined within the entity or attribute.  
Example: "Customer ID" could be the primary key for the "Customer" entity.

### 4. Relationships
Relationships represent the connections between entities. These are shown as **diamonds**.  
A relationship describes how one entity is related to another, such as "places" between a "Customer" and an "Order."  
Example: A "Customer" **places** an "Order."

### 5. Cardinality
Cardinality refers to the number of instances of one entity that can be associated with another entity. It is usually depicted using symbols like:
- **1** (one-to-one)
- **N** (many-to-one)
- **M** (many-to-many)

Cardinality helps in understanding the limits of relationships.

### 6. Foreign Key
A foreign key is an attribute in one entity that points to the primary key of another entity. It creates a link between two entities.  
Example: "Customer ID" in the "Order" entity is a foreign key that links to the "Customer" entity.

## Types of Relationships

- **One-to-One (1:1)**: One instance of an entity is associated with one instance of another entity.
- **One-to-Many (1:N)**: One instance of an entity is associated with multiple instances of another entity.
- **Many-to-Many (M:N)**: Multiple instances of one entity are associated with multiple instances of another entity.

## Example ERD Scenario

Let’s imagine a simple scenario where a "Customer" places an "Order," and each "Order" contains multiple "Products."

### 1. Entities:
- Customer
- Order
- Product

### 2. Relationships:
- A Customer **places** an Order (1:M relationship).
- An Order **contains** multiple Products (M:N relationship).

## ERD Diagram Representation (in Markdown with a simple diagram)

Below is a basic representation of the ERD for the scenario described:

```markdown
# ERD Example: Customer, Order, Product

## Entities and Attributes:

- **Customer**  
  - CustomerID (Primary Key)
  - Name
  - Email

- **Order**  
  - OrderID (Primary Key)
  - OrderDate
  - CustomerID (Foreign Key)

- **Product**  
  - ProductID (Primary Key)
  - ProductName
  - Price

## Relationships:

- **Customer** [1] -- [M] **Order**
  - A customer places many orders.
  
- **Order** [M] -- [M] **Product**
  - An order can contain multiple products, and each product can appear in many orders.

+-------------+      +------------+      +-------------+
|  Customer  |      |   Order    |      |   Product   |
+-------------+      +------------+      +-------------+
| CustomerID  |<---->| OrderID    |      | ProductID   |
| Name        |      | OrderDate  |      | ProductName |
| Email       |      | CustomerID |----->| Price       |
+-------------+      +------------+      +-------------+
      |                   |  
      +-------------------+
            places

