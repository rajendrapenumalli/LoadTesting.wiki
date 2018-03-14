Welcome to the LoadTesting wiki!

Main Objective of Performance Testing
1. Speed
2. Sclability
3. Stability


Tools:
1. Jmeter
2. LoadUI
3. HP Load Runner

Concepts

Measurements -Significance

Types of Tests:
1. Regression Test              Per build
2. Endurance Testing            At normal workload over an extended amount of time
3. Spike Testing                
4. Stress Testing
5. Bench Mark Testing           




Server Side Resources:
1. CPU
2. Memeory
3. Bandwidth NW IO
4. Disk I/O

Tuning Areas:
1. Software configuration issues — 
            Often settings are not set at a sufficient level to handle the workload
               Increasing Heap Size
               Increasing Connection Pool Size

2. Insufficient hardware resources — 
            Performance testing may reveal physical memory constraints
            Low-performing CPUs.

Test Environment:
1. Subset of production system with fewer servers of lower specification
2. Subset of production system with fewer servers of the same specification
3. Replica of productions system
4. Actual production system



Symptoms:
1. Cannot handle the desired number of concurrent tasks
2. Results could be delayed
3. Errors could increase
4. Unexpected CPU Utilization
5. Unexpected DISK Utilization
6. Memory Leaks
7. OS Limitatations
8. Poor network configuration

Server metrics to Monitor while Running Load Testing:
1. Throughput
2. Response Time
3. Identify Benchmark Server Performance or Success Criteria

Other Valuable information
1. CPU Usage
2. Memory Usage
3. Network Bandwidth
4. Disk Read Write(I/0)
5. Load Avarages
7. Swap memeroy

metrics used in performance testing
1. Response time
2. Wait time
3. Average load time
4. Peak response time
5. Error rate
6. Concurrent users
7. Requests per second
8. Transactions passed/failed
9. Throughput
10. CPU utilization
11. Memory utilization


While Testing Reports following  
1. Data records in DB
2. Data in different Time intervals
3. Production Data Copy
4. Synthetic Data

Componenets of System:
1. Client
2. Server/application

In application a part of the code block may call other we services.
Each web service may be running in different domain
Analyzing  Calling Application Taking Time+Web service 
 




