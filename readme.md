# Manager1923 - Battlefield 1 Server Management Tool
### **Manager1923 - Battlefield 1** (also known as **Manager 1923**) is a tool for ___advanced Server Management___, Server Browser, Live Playerlist, Player Statistics, Discord Bot and more!!
 
**Website:** [Manager1923 - Battlefield 1 Server Manager](https://manager1923.wispbyte.org/)
 
* It is free and works in your browser. You don't need to install anything!
* If you want, you can also use the [Windows desktop app](https://manager1923.wispbyte.org/download).
* Languages: English, Turkish and Simplified Chinese.
___
### FAQ:
- Why is it not Open Source?
  - Not yet, BUT it will be! I need to be sure that no private keys, APIs (EA, BF1 and Blaze APIs), data or anything else is leaked. When I am sure about all of them, I will push the files / code.
- ~~Why do I need to send an application form?~~
  - Application form is removed. Everyone can use it free. You need register / sign in for many features.
  - ~~The Manager1923 - Battlefield 1 project is still in development, so I want to know who the members are. If someone tries to attack, I can detect it easily. The application system will be removed when the project is open sourced.~~
- What can I use without an application?
  - Server Browser, Player Statistics, Platoon Search, Guides and the Peacekeeper Tool are open to everyone.
- More questions? Check the [FAQ page](https://manager1923.wispbyte.org/faq).
 
___
 
## Operation Mode System is added!
* You can now set your community server to "Operation Mode"!
* You need to apply for your server first. Applications are open to everyone and I check them manually.
* You can choose your map rotation:
  - Original Battlefield 1 Operation rotations.
  - All Operations rotation.
  - Custom Operation rotation. (You choose the operations and their order. When an operation is finished, the system automatically changes the map to the next one in your list. _This one is still being tested._)
* The system tries again and again until your server gets the operation you want (this is called "card draw"). It can take a long time, but you can close the page, it continues in the background.
* Your server settings and map list are backed up before it starts. When you stop the operation, your old settings come back!
* Step by step guide: [How to enable Operations on a Battlefield 1 server](https://manager1923.wispbyte.org/operations-mode)
 
___
 
## Battlefield 1 Peacekeeper Easter Egg Tool is added!
* The [Peacekeeper Tool](https://manager1923.wispbyte.org/peacekeeper) helps you unlock the Peacekeeper revolver step by step. All 7 missions are on one page!
* Solvers for the Morse code, candle, sandbag / floor and labyrinth puzzles.
* Video for almost every step, 3D views and progress tracking.
* There is also a [Peacekeeper Guide](https://manager1923.wispbyte.org/features/peacekeeper-rehberi) with a 3D model, animations, sounds and weapon stats.
 
___
 
## Why am I calling it an _Advanced Server Management Tool_?
 
* ONLY KICK PERMISSION SYSTEM!!! _I will explain it in more detail below_
* CHANGE SERVER SETTINGS WITHOUT STARTING THE GAME!!!
* TEMPORARY ADMIN AND VIP SYSTEM!!!
* PLATOON SEARCH AND BAN SYSTEM!!!
* OPERATION MODE!!!
* DISCORD BOT!!! You can manage your server from Discord.
* More stable and fast vBan system. No ban list limit!
* Evidence support for kick, ban, vBan and blacklist.
* Custom and quick reasons for kick, ban and vBan.
* Transfer all in-game bans to vBan easily!
* Remove all bans / vBans. Also, if you want, you can also remove bans which one has specific reason category!! For example, you can remove all bans for which the reason "Rule Violation" was selected.
* Vote kick system on Discord.
* Map Scheduler! Set maps, modes and rotations by day and hour. The map only changes when the round is finished.
* Skip the long end of round screen automatically.
* Team Balance system with your own rules.
* Round scores and daily, weekly and monthly Leaderboards!
* Templates for server settings!! You can return to your old settings easily.
* Advanced Log System and Log support for Discord servers!
* Player History system. You can see who joined your server and when.
* and more!!
___
 
### Detailed explanations:
* Only kick permission system:
  - Groups and servers have a special role system. You can give someone only the kick permission, without making them an in-game admin!
 
| Roles | Permission | More Detail |
| --- | --- | --- |
| Owner | All Perms | Groups can have 2 Owners. Only Owners can add servers, bots and EA accounts. |
| Manager | Manage Members, Admins, VIPs, Blacklist, Server Settings | Kinda same as Owner but with a few differences. |
| Admin | Kick, Ban, vBan, change map, move player, etc. | Same permissions as in-game admin. |
| Moderator | Kick and Move player | They can see the banlist, vBan list etc. but can't change them. |
| Member | View Live Playerlist | This role is mostly given when a temporary role expires. |
 
* Temporary admin / VIP system:
  - If you add a Time-Limited in-game admin / VIP, the system automatically removes them from the game when the time expires.
  - If you add a Time-Limited in-system manager / admin / moderator, the system automatically changes the user's role to member when the time expires.
 
* vBan system:
  - vBan (virtual ban) is not saved in the in-game ban list, so the in-game ban limit doesn't matter.
  - If a vBanned player joins your server, the system kicks them automatically every time.
  - You can use it for 1 server or for your whole group. Time-Limited vBan is supported too.
 
* Discord Bot: [How to add the bot](https://manager1923.wispbyte.org/discord-bot)
  - Player stats, player comparison and server info as image cards.
  - Kick, ban, vBan and vote kick commands. Permissions come from your roles on the website, so nobody can use a command without permission.
  - Live playerlist and leaderboard boards that update themselves in your Discord channel.
  - Players can link their Discord account with their in-game name.
  - You can manage these from the Discord Panel on the website.
 
* Server Browser: https://manager1923.wispbyte.org/homepage
  - See the map, mode, players and rotation of Battlefield 1 servers without logging in.
  - Player count graph from the last 24 hours to the last 1 year.
 
* Player Statistics: https://manager1923.wispbyte.org/players
  - Search with EA ID, PID or UID.
  - K/D, KPM, SPM, accuracy, play time, name history, platoons and cheater ban status.
 
* Platoon Search system: https://manager1923.wispbyte.org/platoons
  - The [original platoon companion site](https://companion.battlefield.com/companion/) doesn't have a page system.
  - But with the Manager1923 Battlefield 1 tool, you can search and inspect more platoons page by page. You can also ban platoons: their members get kicked when they join your server, and you can add them to your blacklist automatically.
  - You can see which servers platoon members are playing on right now.
 
| Comparison | Companion website | Manager1923 BF1 |
| --- | --- | --- |
| Platoons per Page | 10 | 10 |
| Is Page switching allowed? | NO | YES |
| How many platoons are shown? | ONLY 10 | All Platoons Matching the Search Term |
| See Platoon Members | YES | YES |
 
* Emblem Editor: https://manager1923.wispbyte.org/emblems
  - Create Battlefield 1 emblems with layers in your browser, share them and like others.
  - You can also apply an emblem to your EA account. (experimental)
 
* Community ban list: https://manager1923.wispbyte.org/cbans
  - You can report cheaters with evidence. The community ban team checks the reports and approved bans are public.
 
* API: https://manager1923.wispbyte.org/api/docs
  - Public API for server info, players, teams and player stats. Group owners can create API keys for their own bots and tools.
 
___
 
## AND MORE FEATURES! YOU CAN TRY!!
See all of them here: [Manager1923 features](https://manager1923.wispbyte.org/features)
 
> [!WARNING]
> You need to use the Server Owner's sid / remid cookies while creating a group to use all features.
>
> You can also use an in-game admin's sid / remid cookies for kick, ban, vBan, move player, change map etc. but you can't access all server permissions (like some in-game server settings). This is not my problem, EA / Blaze wants Server Owner Auth for some processes.
>
> For safety, do not play with the account you added to the system. It is not causing any problem yet, but I recommend playing with a different account. During card draw (Operation Mode), that account gets disconnected from the game.
 
> [!NOTE]
> If you found a bug, or you have a problem / suggestion, please join the [Manager1923 Support Server](https://discord.com/invite/VzKTc9XwHP) and create a ticket.
>
> You can donate to this project. All donations will be used to improve the system.
>
> Manager1923 is a community project. It is not affiliated with or endorsed by EA or DICE.
 
> discord: faruq_q | [Manager1923 Support Server](https://discord.com/invite/VzKTc9XwHP)
 
