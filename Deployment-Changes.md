# In the case that deployment changes are unable to be made by the Deployment Manager (Jun Lim), this is the order of people assigned to deploy:
1) Aidan Wu
2) Jean Kim
3) Connor Wang

## Following these steps:
* Download .pem file for key if not already downloaded
1) Ensure that location is set to us-east 1 (N. Virginia) and the .pem file is downloaded (can be found when scrolling down on the instance - instructions below) 
2) Sign into the AWS account - password can be found on Slack team channel
---
![image](https://user-images.githubusercontent.com/87632049/169731824-f38e8b5e-8cef-4420-b324-858646a1530d.png)
---
3) Navigate to EC2 instances, find instance titled "period5teambigmac"
4) Find button that says "Connect" - Connect either through SSH Client or built-in Amazon client (EC2 Instance Connect)
5) If connecting through SSH (Command Prompt), do "cd * file directory that the .pem file is in *" then copy and paste the example below #4 into your prompt

## Update Procedure:
1) cd ~/tri3teambigmac
2) git pull
3) pip install -r requirements.txt
4) sudo systemctl restart homesite.service


