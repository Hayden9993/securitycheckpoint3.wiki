# Task 1: Deploy FortiGate VM
  
For the first task we simply deployed the azure template with the following fields:
  
![image](https://github.com/user-attachments/assets/4d19b3a4-db71-4999-9479-34dfc47bec16)
  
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
  
![image](https://github.com/user-attachments/assets/206a3383-dce0-40ec-bdb7-61b055745cc0)
  
The Fortigate vm internal ip is: ```172.16.8.4``` and the ubuntu vm's is ```172.16.9.4```
  
![image](https://github.com/user-attachments/assets/294a4460-11a0-4035-8c00-1531c256445b)
  
As you can see above our pings were successful to both interfaces.
  
![image](https://github.com/user-attachments/assets/1c376771-80fe-492e-9858-5cd938235e85)
  
And finally from the image above you can see that we were able to successfully ssh onto the protected vm
  
# Task 5: Perform Connectivity Tests and document results
  
The first part of this task requires us to ping the FortiGate interfaces and the external address, 8.8.8.8, from the ubuntu machine that we have just accessed. The two Fortigate interfaces are at ```172.16.8.4``` (external) and ```172.16.8.68``` (internal)
  
![image](https://github.com/user-attachments/assets/37ece04d-2984-4087-ab07-8653b47aebfb)
  
From the two pings to the internal and external interfaces we can see that we were successfully able to connect to the internal interface but not the external interface.
  
![image](https://github.com/user-attachments/assets/11d9ec99-42b7-44bf-8ae6-2ea76375374c)
  
As you can see in the screenshot above we were not able to connect to any external addresses.
  

  


  

  

  

  

  
  
