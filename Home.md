!Welcome to the VanguardsFrontEnd wiki!

**Description:** This JavaScript web app was built to support the game design team for BYU Animation's game project _Vanguards_. As players finish a game, the information about that game is sent to a database, and the front end web app polls that data to present it in a way that is helpful the designer. 

**Functionality:**. 

![](http://i68.tinypic.com/10nwb5f.png)

Account Creation:
An account is required in order to log in to the game and find the available matches. Accounts are created first online in a web browser. Usernames are unique. Once a user has been created using the front end (communicating to the back end API), when they try to log in to the game, they will enter their username and password and the game will send a call to the same back end API which will then validate or reject the credentials. The json schema for a user is as follows:

{
    "username":username,
    "password":password,
    "role":role,
    "account_level":account_level,
}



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

Download Page:
The download page features exciting header text that encourages people to download the build of the game available on the server. The easy-to-use and ecstatically blue download button is a simple and user-friendly way to access the content that people want from the page.

![](http://i66.tinypic.com/rlxudx.png)

Deathmap Page:
The Deathmap page is an exciting tool for the game designers on the project that helps in considerations with level design and knowing where the action happens. Modern game designers don't have the time or the resources to watch every playtest, and the Deathmap page has been designed with the modern game designer in mind. Let the server do the work and reap the benefits of real up-to-date data on the most exciting locations of the map.
![](http://i64.tinypic.com/2dvswf6.png)

Unreal Engine sends Json denoting the time and place of death each time a player dies with the following schema:
{
	"DeathInfo" :
	{
		"DeathTime" : {currentTime},
		"DeathLocation" : {deathX,deathY}
	}
}
This is stored in the database. When a user opens up the Deathmap page, the page requests this information and does math to map the corresponding death locations from the game into the page's map-space. This cutting edge heatmap technology keeps designers informed and games fun.



Ability Data Page:
Our game is currently in development, and one of the features we're currently iterating on a lot is the 4 different abilities characters can have.  Players have the option to mix and match which abilities they have, lending to different play styles and strategies.  We wanted to gain information on what strategies people were leaning towards, as well as eventually support users creating presets so they can get into games faster.  Our solution to this is the Ability Data page!
![](http://i68.tinypic.com/2j280vq.png)

At the beginning of every game, Unreal Engine sends the username, date, and ability choices of every player to the server.  Upon arrival, the server stores it in various forms, keeping track of combinations of abilities as well as single choices.  It also tracks how many times that combination or single ability has been picked, as well as the most recent time it was chosen.  The schema for this stored data is:
{
	Username : {username}
	AbilitySets : [
		{Ability1 : {ability1}, Ability2:{ability2}, Ability3:{ability3},Ability4:{ability4},TimesPicked:{num},LastPicked:{date}
			]
	SingleAbilityPicks : [
		{Ability:{name},TimesPicked:{name},LastPicked:{date}}
			]
}

This feature is also the only feature to currently use authentication.  If you access the page without logging in, it will be empty.  If logged in you will see only your choices, unless you're an Admin and then you can see everyone's in formation.


**Future Work:** 
The web app in its current state is very early and very bare bones, due to the team developing it still learning how to use these technologies.

The games information page currently only has the most basic of game events, which can be helpful, but more events would need to be present on the timeline for it to reach it's full potential. Also really important to future productivity is the ability to filter the games so the user only views games within a certain timeframe.

In the future, the ability for administrators to upload the most current version of the game to the server will be available so that the version the download page delivers is the most current and most exciting to layman users. Calming green is a real consideration for the future of the Download Button in order to balance out the exciting header.

The Deathmap page team is strongly considering replacing the cool blue background of the map with an actual true representation of the real map. The cutting edge technology that makes this possible is still in the making.