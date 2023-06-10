##Amazon AppFlow Features and Requirements

*Amazon AppFlow is a fully managed integrated system that's used to secure data exchange between your Software as a Service applications, such as Salesforce, and your AWS services such as Amazon Simple Storage Service and Amazon Redshift

*AppFlow works really well with AWS PrivateLink, and it routes the data flows through the AWS network instead of over the public Internet

##Requirements to run Amazon AppFlow

- create an AWS account 
- Saas setup
- AWS CloudFormation OAuth
- IAM

##Amazon AppFlow and take a look into flows

-Flow
-Filter
-Data mapping
-Trigger : determines how a flow runs on demand or even 

So run on demand would be when you manually run the flow yourself, run on event is when the run flows in response to an event from a Software as a Service application

##AWS services Quotas

-They are region-specific
-AWS account has 1000 flows per account, ten million flow runs per month, and 1000 concurrent flows at any time.

*The calls will capture events, and that could be events from the console or code calls to the APIs, and if you create a trail, you'll enable continuous delivery of CloudTrail events to an Amazon S3 bucket. So every time someone does something with Amazon AppFlow, you will get a continuous update of logs with AWS CloudTrail.

##Amazon Athena Uses, Components, and Capabilities

*It's an interactive query service that allows you to analyze your data and query your data that exists in Amazon S3. You can use standard SQL, Athena is also serverless, so there's no infrastructure to set up or manage, and you're only going to pay for what you use.

*Athena also supports autoscaling

*Uses

it's great for ad hoc queries with ANSI SQL. It integrates with Amazon QuickSight, for easy data visualization, so you can use Athena to generate your ports or explore the data, and you can use integration with AWS Glue Data Catalog.

*Access

You can access Athena using the AWS Management Console, a JDBC or ODBC driver, the Athena API, you can install the AWS Command Line, then install Athena Command Line. You can use the AWS SDK, and you can use AWS Tools for Windows PowerShell. So there's many different ways that you can access Athena, depending on how you want to use it

- Athena natively supports AWS Glue Data Catalog

-Athena supports a subset of DDL statements, and ANSI SQL functions and operators, to define and query external tables where data resides in Amazon S3. 

##Amazon CloudSearch Functionality and Management

*Amazon CloudSearch

-a fully managed service in the AWS Cloud, that allows you to manage and scale a search solution for your website or your application. You can use CloudSearch to index and search both of your structured data and your plain text.

-To start searching your data with CloudSearch

1. Create a search domain
2. Upload and index data
3. Submit search requests

##Amazon Cloudsearch functionality 

-Data collections
-Documents
-Unique ID and fields

-To make your data searchable, you represent it as a batch of documents
-Batch of documents can be IN json or xml and you upload batch document to your search domain.

-Indexing 
-Facets : is an index field that represents a category that you want to use to refine and filter your search results

-Text processing : So during your indexing, CloudSearch processes the contents of text and text array fields, according to the language-specific analysis that you've configured for that field.

-Sorting results
-Search request

-It does autoscaling

*search domainn and instances 
*RAM and CPU
*Amount of search instances depends on documents and searches

##Amazon Cloudsearch autoscaling 

-Low latency, high throughput performance
-Build index and set search instance type 
-Scale according to uploaded data
-Single instance deployed for search domain
-Automatic scaling when data or traffic increases

##Searching with Amazon clouds-

-Simple
-Structured
-Lucene (defines search criteria)
-Dismax

##Managind Amazon CloudSearch

-Creating and managing domains
-Configuring data indexing
-Uploading and indexing data
-Querying search domains
-Configuring search results

##Amazon Elasticsearch Service

-Deploy, operate, and scale clusters

-Its a no-sql database

-Open-source search and analytics

-Direct access to Elasticsearch APIs

-Scale with API calls or console

- Automatic failure detection

- Begin by creating domain

##Amazon ES Configuration changes

-Blue/green deployment 
-New domain environments 
-User routing after updates complete


##Amazon ES Updates 

-Notifications panel 
-Manual updating
-Update considerations

-informational
-low
-medium-
-high
-critical 

##Multi-AZ Domains in Amazon

-Select region with three AZ for high availability
-Domain deployment across three zones
-Current generation instance types 
-Three dedicated master nodes and three data nodes
-Create at minimum one replica for each index

-Using a VPC
-Monitoring cluster metrics
-Monitoring Elasticsearch logs
-Amazon ES security

##Amazon EMR Features, Advantages, and Architecture

*EMR is Elastic Map Reduce 

-Managed cluster platform
-Big data frameworks

-EC2 instance in a cluster is called a node

-a node type can be a master node, which is the node that manages the cluster, a core node, which is a node with software components that will run your tasks and store your data, and a task node, which is another node with software components that only runs tasks and does not store any data whatsoever.

-Submitting work

-Processing data

-Cluster lifecycle


##Advantages

Cost-effective
AWSintegraton
deployment
scalability
reliability
security
monitoring

##Architecture-

-Storage
-Cluster resource management
-Data processing framework
-Applications

##Setting up Amazon EMR-

-Create AWS account
-Generate EC2 Key pair for SSH

##Amazon EMR Studio

-Data analysis and engineering
-Web-based integrated development environment
-Managed Jupyter notebook
-Amazon EMR Clusters
-AWS single sign-on (sso)

##EMR notebook-

So an EMR notebook is a serverless notebook, and you can use it to run queries and code. It's used a lot in the machine-learning world, as well as data analytics. And unlike a traditional notebook, the content of the notebook itself run in a client and these commands are executed using a kernel on the EMR cluster. Notebook contents are also saved to Amazon S3 separately from any cluster data, so you have that long-term durability and you can reuse the data as you need it.

##AWS Glue Functionality, Concepts, and Components

-Brings all the data together
-Extract, transform, load (ETL)service
-Categorize, clean, enrich, move

-Build data warehouses and data lakes 
-Generate output streams
-API operations 
-AWS glue console

-Provision and manage resources
-Jobs created using table definition in data catalog

##AWS Glue data sources

*Well, it can get it from data stores such as Amazon S3 or Simple Storage Service, Amazon Relational Database Service, so MySQL, Microsoft SQL, PostgreSQL, third-party JDBC databases, Amazon DynamoDB, which is the NoSQL database, and MongoDB and Amazon DocumentDB.

##AWS Glue data targets

Amazon S3, you have the Amazon Relational Database Service, you have third-party JDBC databases and MongoDB and Amazon DocumentDB

##AWS Glue concepts
-job
-crawler
-script
-trigger

##Main compnents
-aws glue console
-Data catalog
-crawler and classifiers
-ETL operations 
-streaming ETL
-Jobs system


##AWS Glue and schemas

-Semi-structured
-Relational 

*other consideration

-security
-populating data catalog

##AWS Lake Formation Functionality and Components

-Managed service 
-Build, secure, and managed data lakes
-Automates tasks and simplify setup

##AWS Lake formation functionality-

1 Register amazon s3 buckets and paths
2 Manage data flows
3 Create and manage data catalog
4 define access policies to metadata and data

##Components
-Lake formation console
-Lake formation API and CLI
-Other AWS services

##Getting started with AWS Lake formation

*First thing you need to do is create that AWS account. You want to create an administrative IAM user, create an IAM role for workflows, create a data lake administrator, configure your Data Catalog, then optionally permit data filtering on Amazon EMR clusters, and optionally provide access to Data Catalog encrypted key. And that's it. Once you're ready to go, you can start ingesting data from your sources into your data lake.

##AWS Lake formation security considerations

-Data protection
-infrastructure security
-Access control to metadata and data 
-security event logging


##Amazon Kinesis Data Streams Activities & Advantages

-Real-time collection and processing of data records
-Kinesis data streams applications

#Amazon kinesis data streams activities

-Log and data feed processing
-Real-time metrics
-Real-time data analytics
-Complex processing or streams

#Advantages-

-Real-time data aggregation
-Durability and elasticity
-Reduces operational load
-Concurrent processing
-Fault-tolerant data consumptiion

##Working with kinesis data stream

-Know initial size
-Creation
-Updating

##Other considerations

-high level architecture
-Producers
-Consumers
-Quotas and limits

##Creating an Amazon Kinesis stream

-search cloud9 
-create enviornment
--give name (DataIngestion)
--configure(default)
--create environment

*producer sends it to kinesis and consumer reads

-Open terminal 

--aws sts get-caller-identity(give this smd for user info)
The output includes the "Account", the "UserId" and the "Arn".

--curl -s https://data-processing.serverlessworkshops.io/client/client.tar | tar-xv

-search kinesis -create data streams 
create wildrydes
./producer
........................................
(check under monitoring in kinesis will see metrics)

-in new terminal 
./consumer


##Aggregating an Amazon kinesis stream

-So this application that we're going to deploy is going to read from our previous Amazon Kinesis Data Stream, and make calculations like total distance travel, and give it back to us in a summarized form.

-srch cloud9
-search kinesis

*Important points-

Which services are necessary to create a solution that allows users to process data from Kinesis and store it in a NoSQL database solution?

ans - IAM
Lambda
kinesis
dynaodb

Which option is available to the user to be able to perform queries on the data that exists in S3, without having to leave the S3 console?
s3 select

Data Lake requires the use of additional AWS services to perform its function of building, securing, and managing data lakes. Which of the options are the services that data lake deems essential?
IAM
aws glue














