## Logging authprive on Linux

client config:

```
user.notice @172.16.50.5

authpriv.* @172.16.50.5
```

![image](https://github.com/user-attachments/assets/116b20ff-0383-46ab-bbcf-a802cbc8441b)

## Dropping in the Config for Log Server

Recomment Out the Following Lines:

![image](https://github.com/user-attachments/assets/7bf53818-b5df-4b5e-ba84-3a29f2242601)

We then dropped in the following file on /etc/rsyslog.d/03-sec350.conf

![image](https://github.com/user-attachments/assets/1818bc9b-3333-490e-a87a-213456ffcf71)

## VyOS Commands

located in my earlier vyos cheatsheet (Will be putting all my VyOs stuff here)

https://github.com/JNicholls2026/SEC-350-Enterprise-and-Network-Security-Controls/wiki/VYOS-Commands