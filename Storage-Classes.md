# Storage Classes
* Amazon S3 Standard - General Purpose
* Amazon S3 Standard-Infrequent Access (IA)
* Amazon S3 One Zone-Infrequent Access
* Amazon S3 Glacier Instant Retrieval
* Amazon S3 Glacier Flexible Retrieval
* Amazon S3 Glacier Deep Archive
* Amazon S3 Intelligent Tiering

## S3 Standard – General Purpose
* 99.99% Availability
* Used for frequently accessed data
* Low latency and high throughput
* Sustain 2 concurrent facility failures
### Use Cases: 
* Big Data analytics
* mobile & gaming applications
* content distribution

## Amazon S3 Standard-Infrequent Access (S3 Standard-IA)
* For data that is less frequently accessed, but requires rapid access when needed
* Lower cost than S3 Standard
* 99.9% Availability
### Use cases:
* Disaster Recovery
* backups

## Amazon S3 One Zone-Infrequent Access (S3 One Zone-IA)
* For data that is less frequently accessed, but requires rapid access when needed
* Lower cost than S3 Standard
* High durability (99.999999999%) in a single AZ; data lost when AZ is destroyed
* 99.5% Availability
### Use Cases: 
Storing secondary backup copies of on-premises data, or data you can recreate
• Low-cost object storage meant for archiving / backup
• Pricing: price for storage + object retrieval cost
## Amazon S3 Glacier Instant Retrieval
* Low-cost object storage meant for archiving / backup
* Pricing: price for storage + object retrieval cost
* Millisecond retrieval, great for data accessed once a quarter
* Minimum storage duration of 90 days
## Amazon S3 Glacier Flexible Retrieval (formerly Amazon S3 Glacier):
* Low-cost object storage meant for archiving / backup
* Pricing: price for storage + object retrieval cost
* Expedited (1 to 5 minutes), Standard (3 to 5 hours), Bulk (5 to 12 hours) – free
* Minimum storage duration of 90 days
## Amazon S3 Glacier Deep Archive – for long term storage:
* Low-cost object storage meant for archiving / backup
* Pricing: price for storage + object retrieval cost
* Standard (12 hours), Bulk (48 hours)
* Minimum storage duration of 180 days

## S3 Intelligent-Tiering
* Small monthly monitoring and auto-tiering fee
* Moves objects automatically between Access Tiers based on usage
* There are no retrieval charges in S3 Intelligent-Tiering

### Tiers
* **Frequent Access tier (automatic):** default tier
* **Infrequent Access tier (automatic):** objects not accessed for 30 days
* **Archive Instant Access tier (automatic):** objects not accessed for 90 days
* **Archive Access tier (optional):** configurable from 90 days to 700+ days
* **Deep Archive Access tier (optional):** config. from 180 days to 700+ days

## COMPARISION
![image](https://github.com/user-attachments/assets/1f4ce62a-7799-424b-a8ac-01fa1f3a8ac2)
## PRICING
![image](https://github.com/user-attachments/assets/963aba16-7ccf-4ed2-8971-5f5bda62e67d)
