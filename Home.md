Welcome to the TownWars wiki!  Plugin and wiki wrote by DefineOutside.

### Commands
* /war list - View current wars you are in
* /war declare [town] - Declare war against a town
* /war confirm - Confirm a war against a town
* /war end <town> - Request to end a war without transferring claims.  Money used to start the war is lost.  The town does not have to be specified if a player is only in one war.
* /war surrender <town> - Forfeit the war immediately.  The town does not have to be specified if a player is only in one war.


### How war works
The first stage of the war is prewar.  By default, two minutes is given for both sides to prepare for the war.  During this time, PvP is forcefully disabled in the attacker's and defender's claims.

The second stage is the war.  Attackers win the war by capturing the defender's town.  This is done by standing in the defender's claims for a minute.  To stop camping, attackers glow.  Defenders may pause this capture by attacking any attacker.  This delays the capture for 15 seconds, by default.  Defenders may win by forcing the attackers off of their land or by time running out.  Wars, by default, last for fifteen minutes, including the three-minute pre-war period.  If there are no attackers on the defender's land, by default, the attackers will lose in 20 seconds.

### Placing and breaking blocks
Blocks placed in the defender's claim during the war are rolled back, by default, after 30 seconds.  Blocks broken in the defender's claims by an attacker's claim are restored after a minute.  Containers cannot be broken by the attackers.  TNT is also rolled back during the war and can be placed and ignited directly in a defender's claim.  Blocks placed and broken by defenders are not rolled back.  Attackers can break, but not place, blocks on the defender's home block.  Defenders are encouraged to fortify their home block.