**How to save tables to the map?**  
- Casinokit persist option in [context menu](https://wiki.garrysmod.com/page/The_Context_Menu) of the __table__.
- PermaProps (https://steamcommunity.com/sharedfiles/filedetails/?id=220336312)

**How do you change chip value?**  
For DarkRP the serverside concommand is `casinokit_chiprate_darkrp_money2chips`. That is the amount of money that one chip costs. The default value is `0.1` (ie. one chip is worth 10 darkrp money)

**How do you change the language?**  
Run `casinokit_language en` in serverside console (replace `en` with language of your choice). The language must be installed on server.

**Chip exchange fees**  
By default when exchanging chips back to currency, there is a 1% fee applied. You can control this fee with the convar `casinokit_chiprate_darkrp_exchangefee` (for darkrp money), which is by default `0.01 = 1%`.

**How to remove/disable a currency?**  
The simplest way at the moment is removing the relevant file in `addons\casinokit\lua\casinokit\custom\currencies` folder.

**The table/entity is invisible**  
Some anti-proppush and prop ghosting addons make the table invisible. It can be solved by grabbing the table with physgun (you need to aim at position between chairs and the dealer) and wiggling it around aggressively until it appears, adding it to a blacklist for ghosting, or switching to alternative anti-proppush addons.  

For APAnti the easiest known workaround at this time is to fully disable ghosting with `apa_antipush 0`.