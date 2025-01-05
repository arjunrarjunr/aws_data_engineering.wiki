# Lifecycle Rules
## Transition Actions 
* configure objects to transition to another storage class
* Move objects to Standard IA class 60 days after creation
* Move to Glacier for archiving after 6 months
## Expiration Actions 
* configure objects to expire (delete) after some time
* Access log files can be set to delete after a 365 days
* Can be used to delete old versions of files (if versioning is enabled)
* Can be used to delete incomplete Multi-Part uploads
## Filter Actions
* Rules can be created for a certain prefix (example: s3://mybucket/mp3/*)
* Rules can be created for certain objects Tags (example: Department: Finance)

## Amazon S3 Analytics – Storage Class Analysis
* Help you decide when to transition objects to the right storage class
* Recommendations for Standard and Standard IA Does NOT work for One-Zone IA or Glacier
* Report is updated daily
* 24 to 48 hours to start seeing data analysis