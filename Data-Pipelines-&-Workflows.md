##What Is AWS Data Pipeline

*It has a scope for tolerating false and is repeatable and is easy-to-use with fairly simple drag and drop console within the AWS interface.

*Use case
-able to analyze unstructured data from logs using hive
- Combining this with existing structured data from RDS and then uploading everything to Amazon Redshift for querying and analysis
-Other of the use case could be to copy tables from DynamoDB to Amazon S3, perform transformations and run analytics using SQL and finally load the data to Amazon Redshift.
-Thirdly, one use case could be to copy data from RDS or Redshift tables to Amazon S3 and vice versa. Lastly, it is frequently used for backing up DynamoDB tables to S3 and also to copy data from users local storage warehouses and moving it to Amazon Datastores to make it available for various services.

##Configuring AWS Data Pipeline

*create an AWS Data Pipeline to copy a CSV data files from Amazon S3 to another bucket of Amazon S3

##AWS Data Pipeline vs. AWS Glue

-AWS Data Pipeline is the service that helps users to transfer data on the AWS platform by Defining, Scheduling and Automating all of these tasks while monitoring them from a single location

-AWS Glue is the big data cataloging tool that allows users to perform ETL tasks on the AWS platform

*Data pipeline
-affordable
-infrastructure needed

*AWS Glue
-AWS Glue charges about 44c per data processing unit hour which are built at every second of use
-serverless

##What Is AWS Batch

-AWS Batch service allows developers and data engineers to build efficient and long-running computational jobs that run asynchronously and automatically across various computational instances
-AWS batch is organized into four different components, including jobs, job definition, job queues, and the compute environment
-it provides a simple and scalable solution to users to allow them to manage and monitor their batch computing requirements

*Use cases-
Financial services and life sciences

##What Is AWS Step Functions

*AWS Step Functions is a serverless service that allows users to orchestrate multiple AWS services for accomplishing tasks.
*AWS Step Functions has a limit of 25,000 transitions in a single execution and a payload limit of 1 MB. The free tier however, includes 4000 state transitions per month if they're exceeded, however, they are priced at 0.025$ per 1,000 state transitions. Please note that these are the prices at the time of the recording. Given the dynamic nature of pricing, these could be dated even next week.

*Use Cases

-can be used to create machine learning workflows. The step functions can be used to coordinate various jobs that are required to build, train, and deploy machine learning algorithms.

##Real-time and Video Data Pipelines 

describe how real-time and video data engineering pipelines work

In this video, we will discuss the Data Engineering Pipelines, including real-time data and video data. First of all, let us discuss the factors to consider when choosing a Data Engineering Pipeline. The first factor is the reason for creating the pipeline, including the source of data and the destination of the data. Second factor is the data itself, along with the information about the data volume and whether the data is stored or a streaming data and whether the data follows some structure or it's unstructured data. Finally, it's important to ascertain the use cases for the data. For example, Is the data is to be used for analytics or machine learning or to make a more informed business intelligence decision? Next, let us discuss the case for Real-time data.

In the case of streaming or Real-time data, the pipeline structure typically consist of the origin of the data stream, parsing and filtering of the data into smaller individual events, and then filtering the reduced data set to events of interest for the particular use case. From there on, the pipeline structure consist of data transformation and then loading the data into destination data lake. Real-time data is collected from various sources such as logs, mobile devices, or sensors. Then is send to stream processing platforms

such as Amazon Kinesis. From Amazon Kinesis data can be sent for data ingestion to a data lake, and as we've discussed earlier, data lakes are based on object storage services such as Amazon S3. Once the data transformation and data ingestion steps are successful, the process data can be analyzed immediately using Amazon services or can be utilized for machine learning applications. Now let us discuss the Video data pipeline, video data coming from devices is loaded to Amazon Kinesis video streams, from where it can be sent to Amazon Rekognition, which is a machine learning service that analyzes the video streams and identifies objects, people, text, or scenes within the video. The processed video stream can then be sent directly to Amazon EC2 or Kinesis data analytics or Kinesis Data Firehose. Moreover, we can utilize other Amazon services to invoke other interactions as well.

11. Video: Batch Processing and Analytics Pipelines 

Upon completion of this video, you will be able to describe how batch processing and analytics data engineering pipelines work.
Objectives
describe how batch processing and analytics data engineering pipelines work
[Video description begins] Topic title: Batch Processing and Analytics Pipelines. Your host for this session is Garv Khurana. [Video description ends]
In this video, we will advance our discussion on Data Engineering Pipelines, including Batch processing and analytics. First, we will discuss Batch processing, batch processing pipelines make it easier for the users to manage and monitor batch processing jobs and scale the computational requirements based on the needs. As batch processing is integrated with native AWS services, it makes it easier to automate and configure resources required to manage complex processing pipelines. For example, using AWS data pipeline data from an AWS data source or from a clients databases loaded onto Amazon S3 bucket in various formats. Such as CSV from RDS or JSON coming from Amazon DynamoDB. This data can

then be extracted and transformed using services like Glue or can be loaded into Amazon S3 bucket in its native format. The batch service can then be used to manage various batch processing tasks in such a pipeline.

Next, let us discuss the analytics layer in the Data Engineering Pipeline. Data in an AWS warehouse can be analyze using Amazon EMR, which is a tool for processing and analyzing big data using open-source tools such as Spark, Hive, Flink, and Presto. Data can also be analyzed using Amazon Redshift to gain new insights from it. Amazon Redshift is a cloud data warehouse that allows users to query and combine structure or semi-structured data across the warehouse using standard SQL. It also allows users to save results of the queries back to S3 data bucket for further analytics using services like Amazon EMR, Athena or SageMaker and after a successful data analysis, data from any of these processes can be sent to Amazon QuickSight for creating dashboards and gaining better visual insights.

##Important points-

1. What open-source data analysis tools can be used to analyze AWS warehouse data?
SPARK FLINK
2. What is the role of a ‘Pipeline Definition’ when configuring AWS Data Pipeline?
To specify business logic of data management

3. Which statement about AWS Step Functions is false?
Does not allow changes and addition of steps without writing code