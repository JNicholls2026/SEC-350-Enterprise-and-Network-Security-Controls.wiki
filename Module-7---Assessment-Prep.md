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

## dhcp02 config

```
sudo apt-get update

sudo apt install 
```