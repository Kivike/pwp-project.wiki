# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>

This chapter must provide a good overview of the Web API that your group is going to develop during the course. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

In this Chapter you must describe JUST the RESTful API, NOT THE CLIENT. Remember that client and Web API should be totally decoupled.

<h3>Chapter GOALS:</h3>
<ol>
<li> Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API will be used in the project</li>
</ol>
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 7.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 7.5 points after completing this Chapter. More detailed evaluation is provided after each heading.
</bloquote>

</details>

---

# RESTful API description
## Overview
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the Web API briefly and comment which is the main functionality that it exposes to clients. Focus in the Web API not in the application which is using this API. Take into account that in the end, a WEB API is an encapsualted functionality as well as the interface to access that functionality. This section CANNOT include a description of an application or client that uses the API.  

Justify also why you want to implement this API. Comment why a developer would like to integrate this API into their application. Try to "sell" the API to your potential customers.

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] Clients using this service may implement applications similar to [...]“</em>


Remember: The general description IS NOT just a description of the functionality. Try to market your API to potential customers.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.75 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>1.75 points in this section</strong>
<ul>
<li>The description is clearly written and explains what the API is for: <strong>0.5</strong></li>
<li>The description includes a clear justification of why this project is useful. Why do you want to build this API:</li> <strong>0.5</strong>
<li>The description describes an API - not an application or client: <strong>0.75</strong>
<ul>
<li>This means that the description is written in terms of the functionality it makes available for clients, and internal working of the API</li>
<li> <em>tip</em>: don't think about human users when writing the description - think about machines </li>
</ul>
</li>
</ul>
</bloquote>

</details>

---

:pencil2: *Write here your description*

Game Score API provides a way for tracking and storing scores of any traditional game, such as card games or board games, which do not use digital scoring inherently. The API can be used to track scores real-time, or to simply store the end result of a game. The API can be extended to support games with more complex scoring methods. Past game history can be fetched via the API.

Scores are always saved to an active game. When a game is started, an active game has to be created by a player, which is marked as the host of the game. When creating a game, players have to be assigned to it. Players are also stored as entities and can be searched for with the API. While the game is active, scores can be set for each player. By default only the host can control the score of the game, but host can also add and deny permissions. A game can have an optional game type, which can extend and limit ways the API can be used for that game. Once a game is finished, the game archived, and its scores can no longer be updated, but the data can be accessed as read-only.  Score leaderboard can be used to check the how each player has done in each game type. 
The API enables clients to e.g. keep track of the board game/card game statistics of a friend group or save the state of a longer game session.

Tournaments can be also be created with the API. They consist of multiple games, and the type of the tournament determines how the games are played out.

API can be utilized for any kind of game or app that needs to keep track of scores.

## Main concepts and relations
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users. This section will be used in Deadline 3 to generate the list of resources. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows easily the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>1.5 points:</strong>
<ul>
<li>Concepts are named and described: <strong>0.5</strong></li>
<li>Relations among concepts is clear: <strong>0.5</strong></li>
<li>A diagram that shows relations between concepts is provided: <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---

Each game has a name and is linked to players. One of those player's is marked as a host. A game can have any number of
permissions for accessing the API. Game type defines limits for how many players can be linked, and optional maximum score, which caused game to end. Game type can also define maximum round count, which triggers game to end. Game has status that defines if it is active or ended. Game has player score assigned for each linked player. Leaderboard row has player, game name, and total wins and losses, and win ratio.

![](https://i.gyazo.com/678dd8791990d0173009297aee9419b3.png)

## API uses
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least two clients that could use your Web API. You must explain here which is the functionality provided by the client, and how use the Web API to implement this functionality.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.75 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>1.75 points</strong>
<ul>
<li>The client descriptions are written clearly and explain what they are for: <strong>0.75</strong></li>
<li>Descriptions outline what parts of the API each client uses, and how: <strong>0.5</strong></li>
<li>At least two more examples of clients are provided (1-2 sentences per client):<strong>0.5</strong></li>
</ul>

</bloquote>

</details>

---



:pencil2: *Write here your text*
### Client one: A mobile application for real time scores

The first client could be a mobile application that could be used in real time to track the progress of e.g. a card game.
The application would create a new active game by using Game Score API. Players could be added to the game with the help of the application and then the points round by round/per game could be tracked easily with a couple of touches. By archiving the games game history could also be tracked.

### Client two: a desktop client for saving complicated games

A desktop client could be used to track more complicated games, like e.g. board game/role playing game sessions that span over multiple sessions - the players do not have to remember all the details about the state of the game/or carry a notebook. The client could be used to create a custom game type the state of which could be then saved when the game session ends by using the API. 

### Client three: A card game video game

A card game video game on a computer (multiplayer or singleplayer) could use the API to keep track of the game history. The game could save game history and display it to the user (e.g. high scores) by using the API.


## Related work
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.5 points)</strong>
</summary>


<bloquote>
You can get a maximum of <strong>2.5 points</strong> in this secton:
<ul>
<li>The selected API is similar or related to the project topic: <strong>0.5</strong></li>
<li>The API classified correctly, and is described in terms of offered functionality: <strong>1.0</strong></li>
<li>An example of a client that uses this API is provided, explaining briefly what it does: <strong>0.5</strong></li>
<li>An additional API is provided <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: 

https://developer.amazon.com/docs/gameon/game-api-ref.html

Amazon GameOn Game API is the API used by games for GameOn competitions. It allows players to enter tournaments and matches, get information on those tournaments or matches, modify attributes of matches, tournaments and players, and claim prizes.

Most GameOn Game API actions require an active session ID and key. The client (player) can get this by first registering their device with the API, which gives the user access to a unique player token. This player token is then used when authenticating the client with the API server, which responds with a session key, its expiration date and session ID. After acquiring the session key and ID, the client can get a list of tournaments. This list can be filtered to fit the client’s needs with optional parameters. Client can then get more information about a specific tournament, or directly enter a tournament which automatically places them into a match.

When placed into a match, the client can e.g. submit a score, access the match’s leaderboard or re-enter a match if it allows for multiple tries. All this is match ID specific, different match IDs point to different matches. Tournament information can include prizes. Extra information on prizes can be retrieved with a prize ID.
Overall it is important for the client to keep track of keys and IDs, as the API does not accept requests if they are missing. Client should be built with that in mind.

The API is RESTful, with the client utilising HTTP operations to access the server’s services. Server does not keep a state for the client, instead session key and ID are sent by the client for most API requests. The API does not utilize hypermedia controls, as using it requires the client to know how to use keys and IDs provided by the server.

Amazon GameOn Game API is used by Beach Buggy Racing 2 for tournaments. The developer behind the game Vector Unit Inc also says that weekly tournaments are now an important retention and engagement mechanic. The game client is closed source, but we can guess that the developers use related Admin API to create those tournaments, and that the client joins the tournaments and matches through GameOn Game API. 

Additional related API can be seen here: https://github.com/chdprimary/bowling-rest-api
It is an API made for flask, used for keeping track of bowling game scores.


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|API description|Roope Rajala|1 h|
|Main concepts and relations|Roope Rajala|3 h| 
|||| 
|||| 
|||| 
|||| 