# The Server
The server can be started by calling `node server.js`.  
The server also supports some parameters:  
start in displaymode(default): `-dm`  
start in consolemode: `-cm`  
The server saves the rankings of the players in a simple NeDB database.

## displaymode
The server opens a webpage running on port 8080.  
On this page, the current card on the table and the remaining time is shown.  
It also shows the current player and a list of the players.

It also opens a page running on port 8090, where the clients will connect.  
This page only shows the clients cards.

## consolemode(feature, not yet included)
The server opens only a page for the clients on port 8090.  
On this page the client sees his cards, the current card, the current player and a list of all the players.

## Ranking System
The ranking system is as simple as it gets.  
Every player has a default amount of points when they first login (about 10000).  
After a game the winning player receives points whereas the losers are losing points.  

The last player loses/first player wins 100 percent of the points.  
The players in between will get points assigned by a dynamically calculated percentage.  
This will set the percentage for the last/first player to 100 percent. The player in the middle plus one (depends from where you're coming) will be set to 0 percent for the first calculations. This process will then be flipped and repeated.  
Example:  
8 Players
1. Player 8 will be assigned 100 percent, player 4 will be assigned 0 percent(for calculation purposes).
2. The percentages for players 7 to 5 will be calculated(75%, 50%, 25%).
3. Player 1 will be assigned 100 percent, player 5 will be assigned 0 percent(for calculation purposes).
4. The percentages for players 2 to 4 will be calculated(75%, 50%, 25%).  
Finaly the percentages look like this:  
| **Player** | **Percentage** |  
| -------- | -------------- |  
| Player 1 | +100% |  
| Player 2 | +75% |  
| Player 3 | +50% |  
| Player 4 | +25% |  
| Player 5 | -25% |  
| Player 6 | -50% |  
| Player 7 | -75% |  
| Player 8 | -100% |