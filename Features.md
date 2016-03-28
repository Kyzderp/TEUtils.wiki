TE Utils is a mix of several, oftentimes unrelated, features all packed into one mod.

###WorldBack
This attempts to use /moveto (/mt, /world) to send you to the world that you were last on; in effect, it's /back, but for worlds instead. Note that you must be Vip+ in order to use this. Enter the command **/worldback** to use this feature.

###Login Scripts
TE Utils provides per-world, per-player login scripts upon connecting to different worlds. When you first start up Minecraft, it will load the scripts for the particular username that you are using from the config folder under .minecraft/liteconfig/1.8/loginscripts/. 

Upon entering ingame, you can set the login scripts that you wish to use by running the command **/teu script** or pressing the keybind if you have set one (under Options &gt; Controls).

![](http://puu.sh/nWiyc/558d3309ef.png)

The delay between messages controls how many milliseconds should pass in between sending subsequent script lines, to avoid being kicked for spam. The commands or chat lines are the actual login script; put commands or chat you want to say upon logging in, separated by the vertical bar |. For example, "/fly on|/ch p|Hi, I have logged in!" Login scripts are customized per world, so you can be in /ch f by default on some build worlds, and perhaps /ch g in other worlds like Spawn. They are also specific to the player you are using, so if you have two accounts that are different Vip ranks, you may want to for example use /fly on only on your EVip and not add it in your non-Vip login script.

After you have entered the settings, make sure to press the Save button, or your changes will be lost. Press ESC to exit out of the config screen.