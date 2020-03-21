Welcome to the TurnManager wiki!

# Feature List
A list of the features currently planned for Turn Manager.
## Cycle management
A cycle is defined as a specific sequence of player turns. A cycle is separated from each other by its starting point 
(i.e. first turn player in the cycle) and by breaks (between each cycle there is a break).
Commands:
* /tm cycle list
* /tm cycle add <username> [order]
* /tm cycle remove <username>
* /tm cycle swap <username1> <username2>

## Turn changes
When a turn has ended, an automated broadcast is sent out to all players announcing that the current turn has ended and whose turn it is now (if the cycle has not ended). If the cycle has ended, a break is announced.
Commands:
* /tm turn next
* /tm turn announce
* /tm turn reinstate

## Courtesy reminder timer
Provide the turn master with how much time has passed since the turn has started. This functionality is automatic. We have to determine how many minutes to keep track of and who to broadcast this to.

## Teleportation
If you are not blocked, you can teleport to the current turn's player using a command and immediately be switched into gamemode 3 (Spectator Mode).
Commands:
* /tm teleport (Nicholas doesn't like this)

## Turn shields
During a turn, the turn master can disallow specific players from watching (teleporting to and observing) the turn at the request of the player whose turn it is. We have to figure out how to cancel /tp events and how to prevent players from manually approaching.
Commands:
* /tm shield
* /tm shield on - turns on the current player's shield
* /tm shield on <username> - turns on a specific player's shield
* /tm shield off - turns off the current player's shield
* /tm shield off <username> - turns off a specific player's shield
* /tm shield all - adds all (online?) players to the current player's shield
* /tm shield all <username> - adds all (online?) players to the layer's shield
* /tm shield add <username> - adds a specific player to the shield
* /tm shield add <username1> <username2> - adds a specific player to a player's shield
* /tm shield remove <username> - removes a specific player from the current player's shield
* /tm shield remove <username1> <username2> - removes a specific player from a player's shield
* /tm shield clear - clears the current player's shield
* /tm shield clear <username> - clears a specific player's shield
* /tm shield list - lists all players in the current player's shield
* /tm shield list <username> - lists all players in a specific player's shield

## Dates
Keeping track of dates.
* World and Personal Dates - time is sometimes not in sync due to gameplay constraints. Example: battles take time to get calculated, and so players locked in a siege may experience slower time than other players in the world. They need to have their own personal dates.
* Setting World Date - set world date to specific date
* Advance or Turn Back Date by a specified number of days or months or years - like go 10 days into the future, or 2 months back
* Automatic Date Movement - move date automatically ON TOGGLE e.g. toggling date movement means date moves according to Minecraft time, but when off date doesn't move automatically
* Announcing date
* Allow players to check current date
