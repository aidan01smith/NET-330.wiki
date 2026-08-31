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



### Cisco Password Recovery

Requires physical access and a console connection (9600 8-N-1). Causes an outage — plan accordingly.

- **Catalyst 3560 switch — interrupt the boot with the Mode button.** Unplug power, hold **Mode**, replug, keep holding until the SYST LED blinks amber then goes solid green (~15 sec). At the `switch:` prompt run `flash_init`, then `rename flash:config.text flash:config.old`, then `boot`. Answer **no** to the setup dialog.

- **Cisco router — interrupt the boot with a Break to ROMMON.** Power cycle and send **Break** (`Ctrl+Break` in PuTTY) within the first 60 seconds. At `rommon 1>` run `confreg 0x2142`, then `reset`. Answer **no** to the setup dialog.

- **Load the old config back in — direction matters.** Switch: `rename flash:config.old flash:config.text` then `copy flash:config.text system:running-config`. Router: `copy startup-config running-config`. Typing `copy running-config startup-config` too early overwrites your saved config with a blank one — this is the #1 way people turn a password reset into a full rebuild.

- **Set new passwords, then save.**
  ```
  configure terminal
  enable secret <new-password>
  line console 0
   password <new-password>
   login
  line vty 0 15
   password <new-password>
   login
  end
  copy running-config startup-config
  ```

- **On the router, set the config register back to `0x2102`** with `config-register 0x2102` before saving and reloading. Skip this and the router boots blank on every future restart. Confirm with `show version` after reload.

- **Bring interfaces back up.** They often come back administratively down — check `show ip interface brief` and `no shutdown` anything that shouldn't be off.

- **Things that bite first-timers.** `no service password-recovery` on a switch turns the Mode button into a full flash erase (no way around it, that's the point). Break signals are unreliable over cheap USB-serial adapters — FTDI beats Prolific clones. `enable secret` is hashed, so there's nothing to decrypt; the whole procedure is about bypassing the config, not reading it. Back up the config as soon as you're back in.