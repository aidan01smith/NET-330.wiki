# General Refreshers

> Remember to look at the following to jog your memory:

1. Spanning Tree Configuration
2. VLAN Logic so you don't look dumb
3. Cisco IOS (and Dell) commands to do things faster

Cisco Password Reset Page:
[Reset Page](https://www.cisco.com/c/en/us/support/docs/switches/catalyst-2950-series-switches/12040-pswdrec-2900xl.html)


## Procedures For Consoling Into The SwRouter

1. Find the COM port for the serial connection:
    - have PuTTy downloaded
    - plug everything into your machine and switch/router
    - open powershell and enter the command `chgport` 
    - find the COM port and configure that in PuTTy when prompted for the serial setting
    - connect to the hardware