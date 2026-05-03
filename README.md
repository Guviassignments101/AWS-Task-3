# AWS-Task-3
1. Create a S3 bucket, with no public access and upload files to the bucket &amp; view the logs using cloudwatch for the uploaded files.  


Create a S3 bucket, with no public access and upload files to the bucket

<img width="1882" height="771" alt="image" src="https://github.com/user-attachments/assets/72f77a23-77e3-4169-8503-4feb4923e37f" />

<img width="1893" height="844" alt="image" src="https://github.com/user-attachments/assets/4ccc9209-6b80-4a73-acb2-0f52e1fb5d0e" />



Created Cloud Trail

<img width="1894" height="571" alt="image" src="https://github.com/user-attachments/assets/6e907c63-4285-4c0e-bcee-48486b90199a" />


View Logs in CloudWatch

<img width="1916" height="781" alt="image" src="https://github.com/user-attachments/assets/08e8158c-73db-459b-9def-0048d53e72e1" />


-------------------------------------------------------------------------------------------------------------------------------------------------


2. Launch two ec2-instances and connect it to a application load balancer, where the output traffic from the server must be an load balancer IP address

Launch two ec2-instances
<img width="1911" height="767" alt="image" src="https://github.com/user-attachments/assets/59bc6893-712e-4cce-865f-01a36b97d863" />





Create Load balancer >> 
create security group allowing HTTP from internet 

<img width="1906" height="797" alt="image" src="https://github.com/user-attachments/assets/64df1bb3-7422-4a8f-bf66-817bfacb8e5d" />


>> Forward trafiic to Target group (Group of server)

<img width="1910" height="768" alt="image" src="https://github.com/user-attachments/assets/d8762132-496c-4bb4-82f6-f6496777976d" />

Load Balancer 

<img width="1910" height="744" alt="image" src="https://github.com/user-attachments/assets/e60fc49b-8c60-4376-8aa0-907d49e20022" />

Allow traffic to EC2 from loadbalancer 

<img width="1910" height="784" alt="image" src="https://github.com/user-attachments/assets/92a3ea4c-db77-4dff-9316-bfa3ca70399e" />

Final result 

<img width="1874" height="707" alt="image" src="https://github.com/user-attachments/assets/bc2b35cc-f377-4096-bcc8-a0ac91b65bfd" />
<img width="1881" height="701" alt="image" src="https://github.com/user-attachments/assets/5e2a5567-55ac-4f8b-9c31-db19e5fc1e6b" />




