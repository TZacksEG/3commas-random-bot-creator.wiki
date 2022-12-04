Welcome to the 3commas-random-bot-creator wiki!

**How to use random-single.py**

### Installation
* need python3.8 or higher
* git clone https://github.com/TZacksEG/3commas-random-bot-creator.git
* python3 random-single.py

a INI file should be created..

![image](https://user-images.githubusercontent.com/106902748/205497943-51333bc8-eb30-4f4a-a5bc-d4c66de25c6c.png)


* **[settings]**

* **timezone = Africa/Cairo**

* **timeinterval = 1800**

* **debug = False**

* **logrotate = 7**

* **notifications = False**


* **notify-urls** = ['notify-url1']


* **[customer]**

* **3c-account** = your account/accounts number [how to get the account number?](https://github.com/TZEG/3commas-Smart-Trades-helpers/wiki/How-to-get-exchange-account-number-from-3commas)

* **3c-apikey** = [How to Create a 3commas API ?](https://help.3commas.io/en/articles/5599671-3commas-api-creating-an-api-key-for-development)

* **3c-apisecret** = your 3Commas API key secret value.


### **BOT settings that will be used to create the new bots**


* **botnameprefix** = ZCrypto RB-

* **maxbots** = _the maximum number of bots to be created for the given Pair_

* **maxdeals** = 5

* **takeprofit** = 1.5

* **bosize** = 10

* **sosize** = 20

* **maxsocount** = 10

* **maxsoactive** = 3

* **maxactivedeals** = 1

* **pricedev** = 1.2

* **sovolumescale** = 1.0
* **sostepscale** = 1.01
* **min24hvolume** = 100
* **trailing** = False
* **trailingdeviation** = 0.2


## **Then rerun the script again**

![image](https://user-images.githubusercontent.com/106902748/205499311-80ad8d72-59d3-41ad-a356-c5ad7581aa7f.png)

then enter a pair to create bots for 

3commas pairs format _**quote_base**_ example: `USDT_FTM` or `BTC_AVAX`



