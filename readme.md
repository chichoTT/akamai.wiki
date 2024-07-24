This bash script aims to ease the testing of multiple WAF Attack Groups, Bot Manager Standard controls and Bot Manager Premier endpoints. Under the hood is a **curl** command but with a more friendly way to manipulate its parameters. 
Some use cases are:

- **Policy health check**  
A single configuration file can hold different tests to be performed against policy controls in production and staging to confirm they are working. Also, separate configuration files per customer can be used for better organization.
Please note the pre-configured tests for WAF Attack Groups are based on the best practices rules Akamai recommends.

- **BMP endpoint test**  
Just add the proper endpoint URL to the configuration file and run the script. Also, this kind of test can be added as a health check to validate that BMP is covering the endpoint as expected. 

- **AAG penalty box test**  
For this test the script uses the same EdgeIP with no delay between tests in order to trigger the penalty box. For better results use four attack samples followed by six non-attack requests. This [blog](https://ac.akamai.com/community/teams/gss/global-services/security-govt/blog/2020/07/13/penalty-box-lab) explains more about this test.

- **Multiple payload validation**  
If there's a need to validate a large list of payloads against a policy, all of them can be added one per line into the configuration.

Examples of each one of the above cases are listed at the end of this file.

&nbsp;
## General
----------
### Prerequisites
- Bash 3.2.57+
- MacOS, Linux or Windows (bash needs to be enabled)

### Installation
- Download `checker.sh` and the folder `conf` (optional)
- Move the files to any path as long as the script has execution permissions

### Execution
- Edit the initial template `conf/default.conf` (or any other file) with proper parameters
- Run the following command
```
   ./checker.sh -c conf/default.conf
```

### Result
If no errors where found in the configuration file, the test result will contain four lines
```
-------  [ Staging ] [ krs-cmd ]
403
1593550011
18.6313217.1592370091.389552
```
- First line shows the environment and type (if any) of the test
- Second line shows the HTTP response code
- Third line shows the checker ID, this value is added in the **Referer** header so it can be used in the WSA filter if needed.
- Fourth line shows the Akamai reference number if the request was blocked, otherwise it will show '<em>Unable to get AK_REFERENCE_ID<em>'

### Options
When running the script the following options are available:
```
checker.sh -c [<file>] -r [<reference>] -v -e -d -m"
-c    Configuration file.

Optional:
-r    Identifier added to the referer header to filter in WSA.
-v    Verbose mode.
-e    Export results to a CSV file.
-d    Use DNS lookup instead of hard-coded Edge IPs.
-m    Print manual.
```
- The option **-r** adds the configured value to **all** tests in the configuration file. If this option is not used, then the script will add an unique value for every **single** request.
- The option **-v** will provide more information like the curl command used and pragma headers (if any)
- With the **-d** option the script will execute a DNS lookup to get the Edge IP instead of using the set of IPs added in the code. Even though there is a 5 second delay between every test and the IP returned by the DNS lookup is cached by the script (per execution), a DNS resolver may apply some rate limiting if it finds this behavior too aggressive.

&nbsp;
## Configuration File
----------
#### Format
The configuration file is composed by lines in the following format
```
[type]  [environment]  [method]  [host]  [path]  [arguments](optional)
```
|                |                          |
|----------------|-------------------------------|
|type			 |The type of control that will be tested.<br>**atg** : WAF Attack Groups<br>**bms** : Bot Manager Standard<br>**bmp** : Bot Manager Premier<br>**man** : Manual test          |
|environment     |Destination of the request to be tested.<br>**s** : Staging<br>**p** : Production    		|
|method     	 |Method of the URL, **GET** or **POST**  |
|host     	 	 |Host name in the form of **http(s)://www.akamai.com**	 |
|path     	 	 |Testing path or just **/** to match the root |
|arguments     	 |Depending on the type selected, there are different arguments available. This is optional for some tests	 |

&nbsp;
List of arguments available for **atg**:

| Argument | Description                   |
|----------|-------------------------------|
| krs-cmd  |Command Injection |
| krs-xss  |Cross-Site Scripting |
| krs-dos  |DDOS |
| krs-iht  |Invalid HTTP |
| krs-php  |PHP Injection |
| krs-rfi  |Remote File Inclusion |
| krs-sql  |SQL Injection |
| krs-trj  |Trojan |
| aag-wat  |Web Attack Tool |
| aag-wpr  |Web Protocol Attack |
| aag-sql  |SQL Injection |
| aag-xss  |Cross-Site Scripting |
| aag-lfi  |Local File Inclusion |
| aag-rfi  |Remote File Inclusion |
| aag-cmi  |Command Injection |
| aag-wpl  |Web Platform Attack |
| Penalty  |Penalty test (no attack) |

&nbsp;
List of arguments available for **bms**:

| Argument | Description                   |
|----------|-------------------------------|
| aka-arb  |Academic or Research Bots |
| aka-asc  |Automated Shopping Cart and Sniper Bots |
| aka-bib  |Business Intelligence Bots |
| aka-eco  |E-Commerce Search Engine Bots |
| aka-eag  |Enterprise Data Aggregator Bots |
| aka-fia  |Financial Account Aggregator Bots |
| aka-fis  |Financial Services Bots |
| aka-job  |Job Search Engine Bots |
| aka-mda  |Media or Entertainment Search Bots |
| aka-new  |News Aggregator Bots |
| aka-onl  |Online Advertising Bots |
| aka-rss  |RSS Feed Reader Bots |
| aka-seo  |SEO, Analytics or Marketing Bots |
| aka-sit  |Site Monitoring and Web Development Bots |
| aka-soc  |Social Media or Blog Bots |
| aka-war  |Web Archiver Bots |
| aka-wse  |Web Search Engine Bots |
| tra-ikb  |Impersonators of Known Bots |
| tra-dvf  |Development Frameworks |
| tra-htl  |HTTP Libraries |
| tra-wsl  |Web Services Libraries |
| tra-osc  |Open Source Crawlers/Scraping Platforms |
| tra-hbt  |Headless Browsers/Automation Tools |
| tra-dcb  |Declared Bots (Keyword Match) |
| tra-agc  |Aggressive Web Crawlers |
| tra-req  |Request Anomaly |
| act-cok  |Cookie Integrity Failed |

&nbsp;
List of arguments available for **bmp**:

| Argument | Description                   |
|----------|-------------------------------|
| *  |Any body data needed, like a username field |

&nbsp;
List of arguments available for **man**:

| Argument | Description                   |
|----------|-------------------------------|
| *  |Any body data needed (only for **POST** method) |

&nbsp;
## Some examples
----------
Check the status of two **KRS attack groups** for a hostname in staging and production.
```
Config file:
atg s GET https://www.akamai.com / krs-cmd
atg p GET https://www.akamai.com / krs-cmd
atg s GET https://www.akamai.com / krs-php
atg p GET https://www.akamai.com / krs-php

Command:
./checker.sh -c conf/default.conf
```
Check the status of three **BMS categories** in production and export the results to a .csv file.
```
Config file:
bms p GET https://www.akamai.com / aka-soc
bms p GET https://www.akamai.com / aka-wse
bms p GET https://www.akamai.com / tra-dcb

Command:
./checker.sh -c conf/default.conf -e
```
Check the **behavior anomaly** of an endpoint in staging and print the pragma headers.
```
Config file:
bmp s POST https://www.akamai.com /api/endpoint1
bmp s POST https://www.akamai.com /api/endpoint2

Command:
./checker.sh -c conf/default.conf -v
```
Check the AAG **penalty box** behavior by issuing 4 attacks (to warm up) followed by 6 non-attack (room for some 200 OK codes) requests and use 'penalty00' as a referer for WSA filtering.
```
Config file:
atg p GET http://www.akamai.com / aag-xss
atg p GET http://www.akamai.com / aag-xss
atg p GET http://www.akamai.com / aag-xss
atg p GET http://www.akamai.com / aag-xss
atg p GET http://www.akamai.com / penalty
atg p GET http://www.akamai.com / penalty
atg p GET http://www.akamai.com / penalty
atg p GET http://www.akamai.com / penalty
atg p GET http://www.akamai.com / penalty
atg p GET http://www.akamai.com / penalty

Command:
./checker.sh -c conf/default.conf -r penalty00
```
Check the result of **attack payloads** in production, show the pragma headers, use 'test00' as a referer and export the results.
```
Config file:
man p GET https://www.akamai.com /?c=-1%22%20OR%202%2B131-131-1%3D0%2B0%2B0%2B1%20--
man p GET https://www.akamai.com /?c=brand%2Fmilk-makeup%2Fd4jnmonl%27%3Bselect%20pg_sleep%283%29%3B%20--
man p POST https://www.akamai.com / c=-1%20OR%203%2A2%3E%280%2B5%2B167-167%29%20--

Command:
./checker.sh -c conf/default.conf -v -r test00 -e
```
gguevara@akamai.com for feedback