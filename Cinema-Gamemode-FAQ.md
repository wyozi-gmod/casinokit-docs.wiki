__Seats don't work properly (get stuck in ceiling, hold em doesn't work)__  
Make sure you're using the latest Github version of Cinema gamemode. The contents of file `cinema/gamemode/modules/seats/sv_init.lua` should match the contents of https://github.com/pixeltailgames/cinema/blob/master/cinema/gamemode/modules/seats/sv_init.lua

You can also try disabling the chess addon, if you have it installed. It is known to cause some problems with casinokit seats. The problem is on the chess script's end, so it cannot be properly worked around in casinokit.