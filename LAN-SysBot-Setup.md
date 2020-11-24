**THIS IS FOR BOT HOSTS ONLY! Before reading this, you should already know how to set up LAN play on your Nintendo Switch. ([Guide for LAN Play](http://www.lan-play.com/install)) It is highly recommended that bot hosts run LAN bots on servers they own, so that the public servers are not flooded.**

## Getting your Computer to Connect to your Switch
1. Open Command Prompt (**Control + X then hit C** or **Windows Key + R and type "cmd"**).

2. In Command Prompt, type "ipconfig" then hit Enter. Take note of your IPv4 Address (ex. 192.168.0.61) and Default Gateway (ex. 192.168.0.1).

      ![Command Prompt](https://i.imgur.com/HnuM1Po.png)

3. Hit **Windows Key + R** to open Run and type "ncpa.cpl". Then hit **OK**.

      ![Run with ncpa.cpl](https://cdn.discordapp.com/attachments/397846250797662212/778020164398219264/unknown.png)

4. Right Click on the Network you are using and click **Properties**.

5. Double Left Click on "Internet Protocol Version 4 (TCP/IPv4)"

      ![Network Properties](https://cdn.discordapp.com/attachments/397846250797662212/778018960909139998/unknown.png)

6. Use the following IP settings. *NOTE: The IP Address should be what your computer's was (refer to Step 2). Mine happened to be 192.168.0.61, yours is most likely going to be different.* *ANOTHER NOTE: The Default Gateway should be the address from the Command Prompt (refer to Step 2).*

      ![IP Settings](https://cdn.discordapp.com/attachments/397846250797662212/778019577825198120/unknown.png)

7. In the same window, click on **Advanced...**, then click on the top most **Add...**.

      ![Adding IP](https://cdn.discordapp.com/attachments/397846250797662212/778020859003535370/unknown.png)

8. Make the IP Address 10.13.XXX.YYY (whereas XXX and YYY are numbers 0-255 and 0-254, respectively) and the Subnet Mask 255.255.0.0. *NOTE: Do NOT make this the same as your Switch.*

      ![LAN IP Values](https://cdn.discordapp.com/attachments/397846250797662212/778021070766473236/unknown.png)

9. Click **OK** on all of the windows, and Click **Close** on the last window.

10. Finally, in the SysBot client, add the IP Address you selected for your **Switch** and click **Add**.

11. Then Click, **Start All** and if your client looks like the image below, you are one step away!

      ![SysBot Client](https://cdn.discordapp.com/attachments/397846250797662212/778022625196507206/unknown.png)

12. Please refer to the [Routines](https://github.com/oatsfx/OatsBot.NET/wiki/Routines) page to see what is required for LanTrade.