# Data Warehouse Vs Data Lake

Aspect | Data Warehouse | Data Lake
-- | -- | --
Schema | Schema-on-write (predefined schema before writing data) | Schema-on-read (schema is defined at the time of reading data)
  | Extract – Transform – Load (ETL) | Extract – Load – Transform (ELT)
Data Types | Primarily structured data | Both structured and unstructured data
Agility | Less agile due to predefined schema | More agile as it accepts raw data without a predefined structure
Processing | ETL (Extract, Transform, Load) | ELT (Extract, Load, Transform) or just Load for storage purposes
Cost | Typically more expensive because of optimizations for complex queries | Cost-effective storage solutions, but costs can rise when processing large amounts of data


