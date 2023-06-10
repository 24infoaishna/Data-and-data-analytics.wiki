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