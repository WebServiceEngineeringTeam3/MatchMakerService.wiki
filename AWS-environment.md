we have an ec2 instance runing amazon linux to run our spring boot server and nodejs sever. We also have an RDS mysql instance  as our DB. 

To access the ec2 instance log into console.aws.amazon.com.

accountid = 166734506041
IAM user name = matchmaker_developer
password =  jhsfe!eqkbj3r_)

one u login in  make sure you select the US east north virgina as the regaion at the top right corner. 

select services at the top left corner. select ec2 .  select instances. there should be one instance. If its stopped.  select and under actions start the  instance. 


now your can SSH into the machine to start the spring boot server. 
ssh -i <path to pem file>  ec2-user@ec2-52-204-14-41.compute-1.amazonaws.com

once u SSH you will in the ec2-user home directory. run the  redeploy.sh  file to start the spring server. 

