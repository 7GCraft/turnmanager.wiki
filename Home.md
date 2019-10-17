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
* /tm cycle announce
* /tm cycle reinstate

## Turn changes
When a turn has ended, an automated broadcast is sent out to all players announcing that the current turn has ended and whose turn it is now (if the cycle has not ended). If the cycle has ended, a break is announced.
Commands:
* /tm turn next
* /tm turn reset (resets the timer?)

## Courtesy reminder timer
Provide the turn master with how much time has passed since the turn has started. This functionality is automatic. We have to determine how many minutes to keep track of and who to broadcast this to.

## Teleportation
If you are not blocked, you can teleport to the current turn's player using a command and immediately be switched into gamemode 3 (Spectator Mode).
Commands:
* /tm teleport (Nicholas doesn't like this)

## Turn shields
During a turn, the turn master can disallow specific players from watching (teleporting to and observing) the turn at the request of the player whose turn it is. We have to figure out how to cancel /tp events and how to prevent players from manually approaching.
Commands:
* /tm shield on
* /tm shield off
* /tm shield
* /tm shield all
* /tm shield add <username>
* /tm shield remove <username>

## Dates
Keeping track of dates.