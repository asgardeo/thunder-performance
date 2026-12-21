Build Number: 378

Build Date and Time: 2026-12-21--19-50-17

Thunder Pack URL: https://github.com/thunder-id/thunderid/releases/download/v2.0.0-m3/thunderid-gateway-2.0.0-m3-linux-x64.zip

Deployment Pattern: single-node

Thunder Instance Type: t2.nano

Nginx Instance Type: t2.nano

Bastion Instance Type: t3a.large

Database Instance Type: db.t3.medium

Database Type: postgres

Concurrency: 50,200,500

Thunder Instance ID: i-010e4794bc9d3f8f1

Nginx Instance ID: i-0904981b17703cd28

Bastion Instance ID: i-031bd6de533c73dfe

RDS Instance ID: wso2thunderdbinstance7239

Performance Repo: https://github.com/asgardeo/thunder-performance

Pipeline Definition Branch: main

Checkout Ref (code under test): main


## Summary

| Scenario Name | Heap Size | Concurrent Users | Label | # Samples | Error % | Throughput (Requests/sec) | Average Response Time (ms) | 95th Percentile of Response Time (ms) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Client Credentials Grant Type | N/A | 50 | 1 Get access token | 256177 | 0.00 | 426.65 | 115.94 | 187.00 |
| Client Credentials Grant Type | N/A | 200 | 1 Get access token | 255464 | 0.00 | 424.30 | 469.84 | 927.00 |
| Client Credentials Grant Type | N/A | 500 | 1 Get access token | 254519 | 0.00 | 421.02 | 1181.93 | 2431.00 |
| Authorization Code Grant Type | N/A | 50 | 1 Send request to authorize endpoint | 4959 | 0.00 | 8.27 | 10.35 | 15.00 |
| Authorization Code Grant Type | N/A | 50 | 2 Start Authentication Flow | 4959 | 0.00 | 8.27 | 6.32 | 10.00 |
| Authorization Code Grant Type | N/A | 50 | 3 Perform authentication | 4960 | 0.00 | 8.27 | 23.94 | 33.00 |
| Authorization Code Grant Type | N/A | 50 | 4 Obtain authorization code | 4959 | 0.00 | 8.27 | 7.49 | 11.00 |
| Authorization Code Grant Type | N/A | 50 | 5 Obtain access token | 4959 | 0.00 | 8.27 | 14.81 | 20.00 |
| Authorization Code Grant Type | N/A | 200 | 1 Send request to authorize endpoint | 19675 | 0.00 | 32.81 | 15.11 | 31.00 |
| Authorization Code Grant Type | N/A | 200 | 2 Start Authentication Flow | 19673 | 0.00 | 32.80 | 9.49 | 20.00 |
| Authorization Code Grant Type | N/A | 200 | 3 Perform authentication | 19667 | 0.00 | 32.79 | 36.08 | 74.00 |
| Authorization Code Grant Type | N/A | 200 | 4 Obtain authorization code | 19674 | 0.00 | 32.80 | 11.14 | 23.00 |
| Authorization Code Grant Type | N/A | 200 | 5 Obtain access token | 19675 | 0.00 | 32.80 | 21.32 | 42.00 |
| Authorization Code Grant Type | N/A | 500 | 1 Send request to authorize endpoint | 41288 | 0.00 | 68.83 | 219.23 | 511.00 |
| Authorization Code Grant Type | N/A | 500 | 2 Start Authentication Flow | 41308 | 0.00 | 68.87 | 172.97 | 445.00 |
| Authorization Code Grant Type | N/A | 500 | 3 Perform authentication | 41231 | 0.00 | 68.73 | 384.56 | 739.00 |
| Authorization Code Grant Type | N/A | 500 | 4 Obtain authorization code | 41242 | 0.00 | 68.76 | 272.25 | 751.00 |
| Authorization Code Grant Type | N/A | 500 | 5 Obtain access token | 41279 | 0.00 | 68.82 | 214.08 | 417.00 |
| User Authentication with Credentials | N/A | 50 | 1 Perform user authentication | 255755 | 0.00 | 426.30 | 116.85 | 150.00 |
| User Authentication with Credentials | N/A | 200 | 1 Perform user authentication | 253091 | 0.00 | 421.68 | 473.89 | 987.00 |
| User Authentication with Credentials | N/A | 500 | 1 Perform user authentication | 252253 | 0.00 | 419.82 | 1188.34 | 2687.00 |

## CloudWatch Metrics

### Thunder (EC2)
![Thunder EC2 Metrics](cloudwatch/thunder-ec2.png)

### Nginx (EC2)
![Nginx EC2 Metrics](cloudwatch/nginx-ec2.png)

### Bastion (EC2)
![Bastion EC2 Metrics](cloudwatch/bastion-ec2.png)

### RDS
![RDS Metrics](cloudwatch/rds.png)

