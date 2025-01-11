# S3 Access Points
* Amazon S3 Access Points are named network endpoints with dedicated access policies that describe how data can be accessed using that endpoint.
* Access points simplify managing data access at scale for shared datasets in Amazon S3. Access points are named network endpoints that are attached to buckets that you can use to perform S3 object operations, such as GetObject and PutObject.
* Choose an access point in the list, and then choose Edit policy to view or edit the configuration. You can also create a new access point here.
* Each access point has its own AWS Identity and Access Management (IAM) policy. You can configure custom Block Public Access settings for each access point. You can also configure any access point to accept requests only from a virtual private cloud (VPC) to restrict Amazon S3 data access to a private network.

## Access Points – VPC Origin
* We can define the access point to be accessible only from within the VPC
* You must create a VPC Endpoint to access the Access Point (Gateway or Interface Endpoint)
* The VPC Endpoint Policy must allow access to the target bucket and Access Point