## Server Install

**This is all under the assumption that networking is fully configured**

```
curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i
```

**Make Note of Admin Password! Only Time You Will See It**

## Group Creation

Go to the Wazuh Groups Page:

![image](https://github.com/user-attachments/assets/48a44102-bb3d-4e00-9640-ccd60a2894b6)

Click "Add new group"

![image](https://github.com/user-attachments/assets/ddc3b6b2-1b0f-4c48-811b-9d1e9695e556)

Name the group:

![image](https://github.com/user-attachments/assets/03b32a44-9c3b-4ea2-be15-70af8ea46541)

Group will now appear:
![image](https://github.com/user-attachments/assets/0cb17ae3-ef48-4151-b1cc-401728b8404a)

## Agent Install

Go to the agents page:

![image](https://github.com/user-attachments/assets/8fc7cce0-93f7-403a-8396-704e4fa3920f)

Click "Deploy new agent":

![image](https://github.com/user-attachments/assets/2728bb69-c609-452d-bab0-ee54ae5964cc)

1. Choose the OS

2. Choose the Version

3. Choose the Architecture

4. Wazuh Server Address

5. Assign the Agent to a Group

6. Use provided install command
   
7. Use the provided start commands

## Agent Files

Agent Files are on the /var/ossec directory

![image](https://github.com/user-attachments/assets/7bf8931f-e2c1-407b-91ee-ba26a70d4f3e)
