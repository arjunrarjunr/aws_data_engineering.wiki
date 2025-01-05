# Performance Boost Techniques
## Multi-Part upload:
* recommended for files > 100MB, must use for files > 5GB
* Can help parallelize uploads (speed up transfers)

![image](https://github.com/user-attachments/assets/103587cb-9c99-4231-91a7-7e33066d1064)

## S3 Transfer Acceleration
* Increase transfer speed by transferring file to an AWS edge location which will forward the data to the S3 bucket in the target region
* Compatible with multi-part upload

![image](https://github.com/user-attachments/assets/b083649b-713a-47e9-9206-057d332bbbd9)

## S3 Byte-Range Fetches
* Parallelize GETs by requesting specific byte ranges
* Better resilience in case of failures
* Can be used to speed up entire file download

![image](https://github.com/user-attachments/assets/64be0cbb-9008-491c-9afb-1a7618760b7c)

* Or even download a small or any part of file

![image](https://github.com/user-attachments/assets/d155e01c-9dea-4550-b78d-6157bdb54aca)

