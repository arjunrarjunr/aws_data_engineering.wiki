# S3 Event Notifications
* Event is said to have occurred in Amazon S3 Bucket, when an object is,
  * Created
  * Removed
  * Restore
  * Replication
  * ...
* Object name filtering possible (*.jpg)
* Use case: generate thumbnails of images uploaded to S3
* Can create as many “S3 events” as desired
* S3 event notifications typically deliver events in seconds but can sometimes take a minute or longer

![image](https://github.com/user-attachments/assets/888828b6-1b7b-4a38-8a7d-7577c6980bec)

## S3 Event Notifications with Amazon EventBridge

![image](https://github.com/user-attachments/assets/c8494c8e-18a7-476d-a077-b6d1ecb2b31b)


* Advanced filtering options with JSON rules (metadata, object size, name...)
* Multiple Destinations – ex Step Functions, Kinesis Streams / Firehose…
* EventBridge Capabilities – Archive, Replay Events, Reliable delivery
