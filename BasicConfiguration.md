# Welcome to the BasicConfiguration script 

## Feature presentation

This script provides you to configure Windows server basic configuration : 

* Allow RDP connection only with secure authentication
* Setup server name
* Configure network interface

## Prerequisite 

### Module installation
In the repository, you can find a script with the .psm1 extension (the entire file name is BasicConfiguration.psm1). This file is a module file. You must move into a Powershell module file , by default : 

```Powershell

C:\Windows\System32\WindowsPowerShell\v1.0\Modules

```
Into this folder create a folder with the name : BasicConfiguration and put the module file inside. 

To check if the module is well installed , use the command : 

```Powershell
Get-Module -List
```
If you find the module ```BasicConfiguration``` in the list , the module is ready to use

### Data file creation
This script uses a data file (file with .psd1 extension). 
Create a file named Data.psd1 like this example : 

```Powershell

ConvertFrom-StringData @'
LogFile = setup.log
ComputerName = Win2016
IpAddress = 192.168.17.3
IpGateway = 192.168.17.2
IpNetmask = 255.255.255.0
IpDNS = 192.168.17.2
'@

```
## Options availables 
Please find below the list of available options : 

Option | example | Description | Mandatory
--- | --- | --- | --- 
LogFile | setup.log | Log file destination | YES
ComputerName | Win2016 | new name server | YES
IpAddress | 192.168.17.3 | new server IP address  | YES
IpGateway | 192.168.17.2 | new server gateway | YES
IpNetmask | 255.255.255.0 | new server netmask | YES
IpDNS | 192.168.17.2 | new DNS server | YES

## How to use it ? 

It is simple , just execute it : 

```Powershell

.\BasicConfiguration.ps1

```


