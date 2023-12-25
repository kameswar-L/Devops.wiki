Welcome to the Devops wiki!

--- command to install aws cli ---
***

**sudo snap install aws-cli --classic**

--- command to create s3 bucket from AWS cli 
***
**aws s3 mb s3://Mybucket --region ap-south-1**

---List of ec2 instances with only instance id---
***
**aws ec2 describe-instances | jq '.Reservations[].Instances[].InstanceId'***


