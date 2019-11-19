Prevent bots from using powerups
--------------------------------

Due to TF2 retrictions, there is no way to prevent players from collecting powerups in Fortress Blast. As a result, all .json files specifying [powerup locations](/fortress-blast/fortress-blast/wiki/Powerup-locations) on Mann vs. Machine maps should place powerups in areas or corners that bots would find undesirable to travel through. Drops can be disabled with the [ConVar](/fortress-blast/fortress-blast/wiki/ConVars) `sm_fortressblast_drop` set to 0 in `tf/cfg/server.cfg` (assuming only Mann vs. Machine maps are run on the server), and bots won't use powerups if `sm_fortressblast_bot` is set to 0.

Allow bots to use powerups
--------------------------

On the other hand, if the intention is for bots to use powerups, drops can be utilised for this purpose. Even though it is not possible to control players using powerups, it can be controlled which teams _drop_ them. Set `sm_fortressblast_drop` to 2 and `sm_fortressblast_drop_team` to 3 in the aforementioned .cfg file, and adjust `sm_fortressblast_bot_min`, `sm_fortressblast_bot_max` and `sm_fortressblast_drop_rate` to your liking.