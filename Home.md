# Task 1: Deploy FortiGate VM
  
For the first task we simply deployed the azure template with the following fields:
  
![image](https://github.com/user-attachments/assets/e408517b-d8e8-4191-8f37-3939e2f87c13)
  
![image](https://github.com/user-attachments/assets/78d0bf62-0975-43eb-b5fb-f96a778c65ad)
  
![image](https://github.com/user-attachments/assets/f7dd3642-86a6-4732-8d9b-dfe33edbf412)

Now our Fortigate infrastructure has been successfully deployed
  
# Task 2: Deploy Ubuntu Linux 20.04 LTS VM
  
Now we deployed a fresh ubuntu server 20.04 lts vm onto the protected subnet which is FGT01-vnet-2.
  
![image](https://github.com/user-attachments/assets/9f1ba4cc-c9b7-478d-acc5-c6c1ac7403a5)
  
![image](https://github.com/user-attachments/assets/aa3b37ac-b4e5-40b9-ae82-3e2db9906bbc)
  
![image](https://github.com/user-attachments/assets/ec9b45aa-77f3-4a9d-84be-176177a250a9)
  
With the settings above we have successfully deployed our protected vm inside of the protected subnet

# Task 3: Verify connectivity
  
Now that our infrastructure is set up we need to test connectivity. To start we can now access the web gui and utilize the fortigate terminal as shown below.
  
![image](https://github.com/user-attachments/assets/b2436832-b83e-4dc9-b4f4-66ed0f0257f7)
  
The Fortigate vm internal ip is: ```172.16.12.4``` and the ubuntu vm's is ```172.16.9.4```
  

  

  

  
  
