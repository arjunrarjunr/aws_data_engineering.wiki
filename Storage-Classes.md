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