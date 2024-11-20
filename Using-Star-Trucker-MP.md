# Using Star Trucker MP

Use the following instructions to start testing Star Trucker MP. Please note that these instructions may be subject to change as features get added.

You may report problems [here](https://github.com/JayJay34/StarTruckerMP/issues). However, refrain from reporting issues about common things such as port forwarding.

1. After running `Star Trucker.exe` at least once after installation of BepInEx and StarTruckerMP, you can open the config file, `StarTruckMP.cfg`, from `\Star Trucker\BepInEx\config` with any text editor such as Notepad to change its settings.

2. Run Star Trucker, load your save, and press the Right Bracket `]` key to host a server on port 7777. These are the default settings unless changed in the config file.

   By hosting the server, you should automatically be connected as well and can wait for your friends to join.

3. For friends joining, they should press the Left Bracket `[` key. They'll need to have set the host player's IP address in `StarTruckMP.cfg`.

## Hosting via Port Forwarding

You'll need to port forward if playing from separate home networks. **Only the host player will need to do this.**

* Make sure port 7777 TCP/UDP is forwarded in your router before hosting; otherwise, your friends will be unable to connect. [How to Port Forward](https://portforward.com/how-to-port-forward/)

* Provide your Public IPv4 address to friends.

  Any of the following websites can help you find your public IPv4 address:

  1. [ICanHazIP.com](https://icanhazip.com/)
  2. [WhatIsMyIP.com](https://www.whatismyip.com/)
  3. [WhatIsMyIPAddress.com](https://whatismyipaddress.com/)
  4. [WhatIsMyIp.net](https://www.whatismyip.net/)

Port forwarding is NOT necessary if playing on LAN (the same network in your home). Just use the host's local IPv4 address. You can find this by typing `ipconfig` in a Windows Command Prompt or Terminal window. For example, `192.168.50.104:7777`.

<img src="https://github.com/user-attachments/assets/1d334140-9b6b-47bc-9e2b-b0e6b80b5bcb" width="500" alt="Finding your local IPv4 address in Command Prompt.">

## Alternatives to Port Forwarding

If you're not able to port forward, you can use software such as:

* [ZeroTier](https://www.zerotier.com/)
* [Radmin VPN](https://www.radmin-vpn.com/)
* [Hamachi](https://vpn.net/)

After downloading the software of your choice and joining a network together, make sure to use the IPv4 address from the virtual network to join in Star Trucker MP along with port 7777 (unless changed in `StarTruckMP.cfg`).
