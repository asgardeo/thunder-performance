Build Number: 376

Build Date and Time: 2026-12-21--11-01-57

Thunder Pack URL: https://github.com/thunder-id/thunderid/releases/download/v2.0.0-m3/thunderid-gateway-2.0.0-m3-linux-x64.zip

Deployment Pattern: single-node

Thunder Instance Type: t2.nano

Nginx Instance Type: t2.nano

Bastion Instance Type: t3a.large

Database Instance Type: db.t3.medium

Database Type: postgres

Concurrency: 50

Thunder Instance ID: i-0648615b46d06e653

Nginx Instance ID: i-01786f8635c604a9b

Bastion Instance ID: i-049af29258cd1fb4d

RDS Instance ID: wso2thunderdbinstance9150

Performance Repo: https://github.com/asgardeo/thunder-performance

Pipeline Definition Branch: main

Checkout Ref (code under test): main


## Summary

| Scenario Name | Heap Size | Concurrent Users | Label | # Samples | Error % | Throughput (Requests/sec) | Average Response Time (ms) | 95th Percentile of Response Time (ms) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Client Credentials Grant Type | N/A | 50 | 1 Get access token | 257194 | 0.00 | 428.36 | 115.11 | 185.00 |
| Authorization Code Grant Type | N/A | 50 | 1 Send request to authorize endpoint | 4956 | 0.00 | 8.26 | 8.74 | 13.00 |
| Authorization Code Grant Type | N/A | 50 | 2 Start Authentication Flow | 4956 | 0.00 | 8.27 | 5.47 | 9.00 |
| Authorization Code Grant Type | N/A | 50 | 3 Perform authentication | 4957 | 0.00 | 8.26 | 20.76 | 29.00 |
| Authorization Code Grant Type | N/A | 50 | 4 Obtain authorization code | 4957 | 0.00 | 8.26 | 6.73 | 10.00 |
| Authorization Code Grant Type | N/A | 50 | 5 Obtain access token | 4957 | 0.00 | 8.26 | 12.93 | 18.00 |
| User Authentication with Credentials | N/A | 50 | 1 Perform user authentication | 256782 | 0.00 | 428.01 | 116.45 | 150.00 |

## CloudWatch Metrics

### Thunder (EC2)
![Thunder EC2 Metrics](cloudwatch/thunder-ec2.png)

### Nginx (EC2)
![Nginx EC2 Metrics](cloudwatch/nginx-ec2.png)

### Bastion (EC2)
![Bastion EC2 Metrics](cloudwatch/bastion-ec2.png)

### RDS
![RDS Metrics](cloudwatch/rds.png)

