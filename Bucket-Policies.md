# Bucket Policies

## JSON based policies syntax
* **Resources:** buckets and objects
* **Effect:** Allow / Deny
* **Actions:** Set of API to Allow or Deny
* **Principal:** The account or user to apply the policy to

![image](https://github.com/user-attachments/assets/b7804c78-7e34-4920-9a86-0c12834ba21c)


## Use S3 bucket for policy to:
* Grant public access to the bucket
* Force objects to be encrypted at upload
* Grant access to another account (Cross Account)

## Bucket settings for Block Public Access
* These settings were created to prevent company data leaks
* If you know your bucket should never be public, leave these on
* Can be set at the account level

![image](https://github.com/user-attachments/assets/c4400580-000f-457d-9d6d-6072bb0a1283)
