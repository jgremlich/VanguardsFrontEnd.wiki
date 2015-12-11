Welcome to the VanguardsFrontEnd wiki!

**Description:** This JavaScript web app was built to support the game design team for BYU Animation's game project _Vanguards_. As players finish a game, the information about that game is sent to a database, and the front end web app polls that data to present it in a way that is helpful the designer. 

**Functionality:**. 

Games Information Page: 
At the end of a game the Unreal Engine sends a json object to the MongoDB with the following schema:

{
    "GameInfo" : 
    { 
        "gametime" : {gameTime}, 
        "winning_team" : {winningTeam},
        "events" : 
        { 
            "gameStart" : {startTime}, 
            "LeftShrineDestroyed" : {shrineDestroyTime}, 
            "RightShrineDestroyed" : {shrineDestroyTime}, 
            "GameOver" : {gameEndTime} 
        } 
    } 
}

The front end app requests a list of game data objects, following the same schema, and displays the games graphically, giving the game time, the winning team, and a small timeline of the major events of the game:
![](https://github.com/jgremlich/VanguardsFrontEnd/blob/master/docs/images/GamesListScreen.jpg)

**Future Work:** 
The web app in its current state is very early and very bare bones, due to the team developing it still learning how to use these technologies.

The games information page currently only has the most basic of game events, which can be helpful, but more events would need to be present on the timeline for it to reach it's full potential. Also really important to future productivity is the ability to filter the games so the user only views games within a certain timeframe.