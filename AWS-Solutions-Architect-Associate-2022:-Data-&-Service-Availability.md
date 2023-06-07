
**## AWS Disaster Recovery Strategies** -
--------------------------------------

*It's crucial that we have an Incident Response Plan, an IRP.

*There are two key terms that we should be aware of, one of which is the Recovery Time Objective or the RTO and RPO.

1 - The RTO relates to the maximum allowable downtime. The RTO has to be a part of the disaster recovery plan for a given specific system, and steps must be taken and planned ahead of time before an incident occurs to make sure that the RTO can be honored.

2 - The RTO has to be a part of the disaster recovery plan for a given specific system, and steps must be taken and planned ahead of time before an incident occurs to make sure that the RTO can be honored.

* Ways to minimize the impact of failures of some kind -

1. Load balancing - A load balanced application means that client requests are funneled through a load balancer endpoint.

2. S3 Bucket -You can configure replication for S3 buckets across different regions.

3. Data replication - Some database engines have replication capabilities built-in, so that you might have a copy or a replica of a database in another location, like a different region.


NOTE : A pilot light strategy means that we might have the shell of a secondary solution for failure, such as having an auto-scaling group configured but no instances running in the background behind that auto-scaling group.

* Amazon Macie to classify different types of data that you have stored in S3 buckets, so that you can easily identify the data that really does need to be backed up frequently, perhaps in accordance with an RPO.

* Elastic disaster recovery also means that we have a way to quickly launch recovery instances if required, and both failover and failback are supported.

## Configuring Amazon S3 Glacier -
---------------------------------
 Storage classes-

1. Standard-IA(Infrequently accessed) - accessing data once a month with ms access.

2. Glacier instant retrieval - it allows retrieval of data in ms.

3. Glacier Flexible retrieval - the retrieval of data takes up to minutes or hours.

4. Glacier Deep Archive - for very long- term retention with data access less than a year but a retrieval time of hours. 

* There's no way to upload archives or download them. You have to do it using either programmatic API calls or you could use the CLI.

_**aws glacier upload-archive--account-id 436376293329-- vault-name Vault1--body Project_A.txt**_

-> The purpose of a vault is it serves as a container for archives and you can have multiple vaults, if you want to organize different types of archives in different ways. But each vault can have policies that determine who's allowed to get into the vault and manage those archives

* Archive IDs that are stored in the vault.

## Enable S3 Cross-Region Replication (CRR)
---------------------------------------------

* One way to enable data availability for objects stored in an S3 bucket is to enable S3 Cross-Region Replication.

-> existing bucket I have here called budgets-east
-> create bucket (demo-bucket-6782)
-> The one that we want to get into for replication is Management, we need to Create a replication rule ( ReplicationRule1)
-> in this replication rule, I can limit the scope of the rule to replicate only things that match a filter that we specify below. Sometimes you don't want to replicate everything. But if you do want to replicate everything in a bucket, you can simply choose Apply to all objects in the bucket.
-> existing bucket I have here called budgets-east
->Now, it states here that replication requires versioning to be enabled for the destination bucket
->Now, it states here that replication requires versioning to be enabled for the destination bucket
-> You can set the Destination storage class for example, if I turn that on, then I can choose whatever makes the most sense
->Yes, replicate existing objects 

So, the data appears in demo-bucket-6782.

## Enabling S3 Bucket Versioning
--------------------------------

*S3 bucket versioning allows multiple versions of objects stored in the S3 bucket to be stored

*You can also choose to Suspend Versioning. Versioning will no longer take place for new rights to S3 bucket objects.

* We can enable versioning let's say for A file and if we right something new to the file its new version will get created and if we check versions there will be two previous and new one. If we want to delete new version we can permanently delete it.

## Managing S3 Lifecycle Rules
------------------------------

*We know that S3 buckets are a fantastic way to store files or objects in the AWS cloud, and we can control access to those through things like bucket policies. But what's also important is managing the lifecycle of those individual objects in the bucket over time, where you have objects that perhaps aren't modified in a certain number of days, perhaps you want to archive them or change their storage class or remove them.

* Under management tab lifecycle rules can be created.

-> Creating lifecycle rule ( LifecycleRule1)
-> We can choose the scope -> apply lifecycle rule-> create.
-> Creating 1 more lifecycle rule ( LifecycleRule2) with object tags.

## Creating an Elastic Block Store (EBS) Snapshot
-----------------------------------------

*In Amazon Web Services, EBS volumes are separate entities. There are separate resource that we create and then we can attach them to instances.

*We want to maintain business continuity and one way we can do that with EBS volumes is to create EBS volumes snapshots, which are point-in-time pictures of the state of that EBS volume that you can revert to, and you can even copy it to an alternate region.

* For the existing volume we can create snapshot(description - Prior to major configuration change that effects this volume)-> create snapshot

* From actions copy snapshot -> we can enable encryption.

*So, copying a snapshot is another way to ensure high availability of EBS volume snapshots. Now, they're not kept in sync or anything like that, it's a point-in-time copy and that's it. There are no ties to the original, but if you need to get access to it, you have it stored in an alternate location.

## AWS Load Balancer Types
--------------------------
-> Increase application availability
-> Enhances application performance

Types -

1.Application Load Balancer: OSI layer 7, HTTP, HTTPS
2.Gateway Load Balancer: OSI layer 3,4, IP
3. Network Load Balancer: OSI layer4, TCP, UDP

Benfits -

*TLS offload lessens backend instance compute workloads
* WAF-
Is an OSI layer firewall 
