# Automated-Disaster-Recovery-System
⁠Primary application running on EC2
•⁠  ⁠Automated AMI snapshots every 24 hours using Lambda
•⁠  ⁠S3 cross-region replication for data backup
•⁠  ⁠CloudWatch alarm detecting instance failure
•⁠  ⁠Lambda function automatically launching recovery instance from latest snapshot
•⁠  ⁠Route 53 health checks automatically redirecting traffic to recovered instance
•⁠  ⁠SNS sending alert emails when recovery triggers
