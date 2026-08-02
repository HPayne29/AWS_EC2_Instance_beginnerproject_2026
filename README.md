# AWS_EC2_Instance_beginnerproject_2026
Creating my first EC2 Instance in the AWS CLI(using aws student free tier)  
I'm documenting my cloud journey and this will be my first step.
Creating an EC2 instance in AWS. 



I first check out the pre-reqs I need via the AWS console home. 

 First ssing the command aws ec2 run-instance.
Then I used the parameters 
image-id / instance type / key-name / region 
aws ec2 run-instance \
  --image-id " "\ 
  --instance-type t2.mciro \
  --key-name- vockey \
  --region us-east-1 

I didn't attach an S3 or EBS,EFS 
