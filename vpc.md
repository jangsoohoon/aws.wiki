[lambda vpc](https://jetalog.net/91)

***
1. create elastic ip on VPC dashboard - need elastic up for fixed ip
2. start vpc wizard
3. select vpc with public and private subnets
4. put elastic IP that you created into Elastic IP Allocation ID
5. add authorization named AWSLambdaVPCAccessExecutionRole to Exisiting role on Edit basic settings on lambda.
6. put info of vpc to vpc on lambda

7. add IP to what you want to access.
***

[ec2 vpc](https://www.44bits.io/ko/post/communication_between_vpcs__aws_vpc)