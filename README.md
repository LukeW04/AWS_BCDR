# AWS_BCDR
Two assignments one which was researching AWS BCDR plans and another which puts that theory into action while following the brief for the client.

## Part 1 – BCDR Planning (Theory)

In the first part, I focused on:
- Business Impact Analysis (BIA)
- Risk assessment (threat actors, downtime, etc.)
- RTO (Recovery Time Objective)
- RPO (Recovery Point Objective)
- Comparing disaster recovery strategies

From this, I decided to go with a **Pilot Light strategy** because:
- It balances cost and availability
- It’s realistic for a small/medium organisation
- It still gives low recovery times when needed

---

## Part 2 – AWS Implementation (Hands-On)

This is where I actually built the DR solution in AWS.

### What I used:
- **EC2** – to host the application  
- **S3** – for storage + cross-region replication  
- **IAM** – to control access (least privilege)  
- **CloudFormation** – to automate infrastructure  
- **Route 53** – for failover (planned, not fully implemented due to domain requirement)

---

## Key Features

### Multi-Region Setup
- Primary region runs the main application  
- Secondary region acts as the recovery environment  

### EC2 Failover
- In a failure scenario where the primary EC2 is terminated  
- A backup instance is launched in the secondary region  
- Application becomes available again from the recovery region  

### S3 Cross-Region Replication
- Files uploaded to the primary bucket are automatically copied  
- Ensures data is always available in the backup region  

### IAM Role (DR-Admin)
- Created with **least privilege access**
- Can:
  - Start/stop EC2 instances  
  - View instance status  
- Designed specifically for manual disaster recovery  

---

## Testing (Chaos Testing)

To make sure everything actually works, I simulated failures:

### EC2 Failure Test
- Terminated the primary instance  
- Launched the recovery instance in the secondary region  
- Verified the application was accessible again  

### S3 Replication Test
- Uploaded a file to the primary bucket  
- Confirmed it appeared in the secondary bucket automatically  

---

## Challenges & What I Learned

- **IAM permissions** were trickier than expected  
  - Initially couldn’t view EC2 instances due to missing permissions  
  - Fixed by adding `DescribeInstances` and status permissions  

- **CloudFormation issues**
  - Some templates failed initially  
  - Had to troubleshoot and adapt templates to fit my setup  

- **Route 53 limitation**
  - Needs a registered domain (not included in free tier)  
  - Would fully automate failover in a real production setup  

---

## Final Thoughts

This project helped me understand that:
- BCDR isn’t just theory — the implementation is where the real challenges are  
- Even a simple DR setup involves a lot of moving parts  
- Testing (simulating failure) is just as important as building the solution  

The **Pilot Light approach** ended up being the best balance between:
- Cost  
- Complexity  
- Recovery speed  
