# Object Encryption
You can encrypt objects in S3 buckets using one of 4 methods
## Server-Side Encryption (SSE)
### SSE-S3
* Server-Side Encryption with Amazon S3-Managed Keys (SSE-S3) –Enabled by Default
* Encrypts S3 objects using keys handled, managed, and owned by AWS
* Object is encrypted server-side
* Encryption type is AES-256
* Must set header "x-amz-server-side-encryption": "AES256"
* Enabled by default for new buckets & new objects

![image](https://github.com/user-attachments/assets/f9128e61-4419-4d17-8a90-fe12a86c279f)

### SSE-KMS
* Server-Side Encryption with KMS Keys stored in AWS KMS (SSE-KMS)
* Leverage AWS Key Management Service (AWS KMS) to manage encryption keys
* Encryption using keys handled and managed by AWS KMS (Key Management Service)
* KMS advantages: user control + audit key usage using CloudTrail
* Object is encrypted server side
* Must set header "x-amz-server-side-encryption": "aws:kms"

![image](https://github.com/user-attachments/assets/721670f7-c055-408a-828b-087ab78f4198)

#### Limitations
* If you use SSE-KMS, you may be impacted by the KMS limits
* When you upload, it calls the GenerateDataKey KMS API
* When you download, it calls the Decrypt KMS API
* Count towards the KMS quota per second (5500, 10000, 30000 req/s based on region)
* You can request a quota increase using the Service Quotas Console

### SSE-C
* Server-Side Encryption with Customer-Provided Keys (SSE-C) When you want to manage your own encryption keys
* Server-Side Encryption using keys fully managed by the customer outside of AWS
* Amazon S3 does NOT store the encryption key you provide
* HTTPS must be used
* Encryption key must provided in HTTP headers, for every HTTP request made

![image](https://github.com/user-attachments/assets/f36f2599-6132-4a62-90d3-45f280236f59)


## Client-Side Encryption
* Use client libraries such as Amazon S3 Client-Side Encryption Library
* Clients must encrypt data themselves before sending to Amazon S3
* Clients must decrypt data themselves when retrieving from Amazon S3
* Customer fully manages the keys and encryption cycle

![image](https://github.com/user-attachments/assets/773d490d-28bc-485c-85f0-d8db91caa9a5)

## Encryption in transit (SSL/TLS)
* Encryption in flight is also called SSL/TLS
* Amazon S3 exposes two endpoints:
* HTTP Endpoint – non encrypted
* HTTPS Endpoint – encryption in flight
* HTTPS is recommended
* HTTPS is mandatory for SSE-C
* Most clients would use the HTTPS endpoint by default

### Force Encryption in Transit

![image](https://github.com/user-attachments/assets/790c9856-277b-48ae-aa46-ab1be0593dcb)

## Default Encryption vs. Bucket Policies
* SSE-S3 encryption is automatically applied to new objects stored in S3 bucket
* Optionally, you can “force encryption” using a bucket policy and refuse any API call to PUT an S3 object without encryption headers (SSE-KMS or SSE-C)

![image](https://github.com/user-attachments/assets/fef4fc72-2926-4052-9eaa-89e3768768e1)
![image](https://github.com/user-attachments/assets/22e1d9b5-3179-43d4-92ff-d8f451b20530)

> Note: Bucket Policies are evaluated before “Default Encryption”
