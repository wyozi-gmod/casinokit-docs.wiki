You can change the language of all casino kit scripts by setting the following convars:

### Language configuration

__Default language for all players__ (serverside convar `casinokit_svlanguage`)  
Sets the default language for all players. Default value is `en`. The language must be installed to work.

__Language for local player__ (clientside convar `casinokit_svlanguage`)  
Sets the language to be used just for your client. The language must be installed on server to work.

### Adding a new language

Language files are stored in `lua/casinokit/custom/langs/` for the casinokit base and all casinokit scripts. To create a new language copy one of the existing language files (probably English) and change all instances of "en" in both the filename and the first line in the file itself to your language identifier (which by convention is a two character word, eg. "fr").

