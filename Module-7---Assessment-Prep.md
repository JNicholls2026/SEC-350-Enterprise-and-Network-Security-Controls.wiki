# SEC-350 Lab 7.1 Assessment Prep

Several systems in your current environment will be removed the day before the assessment, first thing in the morning.  These include:

* rw01

* fw01

* web01

They will be replaced with:

* traveler02

* edge02

* nginx02

* dhcp02

## edge02 Set Up Part 1

### Basic Configurations

Refer to:

[fw01-james.config.week3](https://github.com/JNicholls2026/SEC-350-Enterprise-and-Network-Security-Controls/blob/main/fw01-james.config.week3.txt)

[fw-mgmt-james.config.week3](https://github.com/JNicholls2026/SEC-350-Enterprise-and-Network-Security-Controls/blob/main/fw-mgmt-james.config.week3.txt)
## nginx02 Config

### Configure Netplan

![{5D918A73-F652-4418-AED5-4BC52293C6EF}](https://github.com/user-attachments/assets/b1d61bef-2813-4ab6-83c6-38db068b06d6)

### Install

```
sudo apt-get update

sudo apt install nginx
```

![{58FF5D58-241E-48A5-9081-F8FEAA361CD3}](https://github.com/user-attachments/assets/0e8d0c7f-2d16-46cf-991e-a7596a37c100)

nginx stores its static pages in /var/www/html just like apache so this makes the basic web setup pretty simple

[index.html](https://github.com/JNicholls2026/SEC-350-Enterprise-and-Network-Security-Controls/blob/main/Midterm/index.html)

## traveler02 config

![{9C8D936F-FAA1-4503-805D-1F851FE0B2F2}](https://github.com/user-attachments/assets/e78a0a91-794a-4fae-bdcb-6eba2ec96762)

keygen:

```
ssh-keygen -t rsa

scp C:\Users\champuser\.ssh\id_rsa.pub james@172.16.200.10:/home/james/.ssh/travel.pub
```

## dhcp02 config

### Configure netplan

[dhcp-netplan](https://github.com/JNicholls2026/SEC-350-Enterprise-and-Network-Security-Controls/blob/main/Midterm/dhcp-netplan.yaml)

```
sudo apt-get update

sudo apt install isc-dhcp-server
```

![{F07F13AC-696A-49BF-AA2F-6B9346FDA7DC}](https://github.com/user-attachments/assets/25436143-6a65-48cf-9ba1-56847df814c6)

![{CEED9C70-FAC0-4A95-AF2A-9140F6DF4D70}](https://github.com/user-attachments/assets/7f9e3e44-e8b4-4060-aae7-38dc4668178f)

## Final FW Configs

[fw01-final-config](https://github.com/JNicholls2026/SEC-350-Enterprise-and-Network-Security-Controls/blob/main/netconfig-fw01-midterm)

[fw-mgmt-final-config](https://github.com/JNicholls2026/SEC-350-Enterprise-and-Network-Security-Controls/blob/main/netconfig-fw-mgmt-midterm)