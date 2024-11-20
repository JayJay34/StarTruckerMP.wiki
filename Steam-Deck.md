# Using Star Trucker MP on a Steam Deck

Note: Compatibility with Linux and SteamOS is NOT guaranteed. StarTruckerMP may work on a Steam Deck if properly installed. 

Updates to Star Trucker, StarTruckerMP, or SteamOS and Proton could break compatibility without notice.

1. Switch to Desktop Mode and follow the first 4 [Installation](https://github.com/JayJay34/StarTruckerMP/wiki/Installation) steps.

2. Right-click on the game in Steam and then click on **Properties**.

3. Under the **General** tab, add the following under **Launch Options**:

```
WINEDLLOVERRIDES="winhttp=n,b" %command%
```

<img src="https://github.com/user-attachments/assets/a6ad33ca-7af3-4ac2-837f-863a9c33ebe7" width="700" alt="Launch Options for BepInEx on Steam Deck">

4. Play Star Trucker normally on Steam to generate config files. It should launch the game using BepInEx if the Launch Options are entered correctly.

5. If joining another player, set their IPv4 address and port in StarTruckMP.cfg ([More Information](https://github.com/JayJay34/StarTruckerMP/wiki/Using-Star-Trucker-MP)) 

6. Return to Game Mode and play Star Trucker normally.

7. Use the Virtual Keyboard or map a button to the key for connecting to a server.

Remove the Launch Options if you'd like to play Star Trucker without BepInEx and StarTruckerMP.
