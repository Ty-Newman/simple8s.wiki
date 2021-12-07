# Feature List
A collection of desired features
- I refence mmr a few times in this doc, that is if we decide the make a proper mmr for this version of the bot, if not we can replace that with each players W/L ratio or something of the sort

## Commands

### !q Command
- User should be able to type !q or a similar command to be entered into a queue
- the queue should be unique in each channel it is called in
- When a user enters a queue the bot should respond telling them that they are in a queue, who else is already in queue and how many more are needed for the queue to pop
- a queue should pop once the 8th user enters the queue
- when a queue pops the bot should @ every user in the q alerting them and asking them to select a mode that will be used for team selection
-- Modes consist of !r (randomly selected) !c (captains pick teams) and !b (teams are mad balanced based on internal mmr) once a mode gets 4 votes it is selected

### !r command / selection mode
- Teams are made randomly from the users in the queue

### !c command / selection mode
- Two captains are selected by the bot (we can either do randomly or maybe the two highest mmr players)
- These captains will receive dms from the bot in order prompting them to pick a player for the team
- captain 1 picks a player then captain two then captain 1 then captain 2 picks then 1 then captain 2 picks his last TWO players then captain 1 picks his last player

### !b command / selection mode
 - The bot makes teams in the most balanced way possible based off of each users mmr
### !l command
- removes the user from the queue
### !active
- displays the match IDs for all active matches (meaning those where teams have been selected but the results have not been repoted)
### !report
- takes in two arguments; The match ID and W or L to denote if the reporting user and his team lost or won the match
- a reported game should no longer be considered active
- once a game is reported each players mmr should be adjusted accordingly
### !leaderboard
- should display the current leader board either as a discord message or a generated webpage (could be restricted to only the top 20 user or sofor a discord message)
### !status
- list all users in current queue

## Admin commands
### !cancel
- cancel command takes in a match ID parameter for a match that has not been reported yet and then removes that match from match history
### !change
- takes in a match ID and a string of W or L
- changes the reported results of the match with the given ID
- adjusts player mmr as needed
### !delete
- takes in a match ID
- deletes that match from match history
- adjusts player mmr as needed
### !clear
- clears the current q of all users

## Database
a discussion should be had about which kind of DB we want to use, for know this section will be written assuming we are using some kind of relation DB like PostgreSQL

A visual Schema can be made using tools like [draw SQL](https://drawsql.app/) or [dbdiagram](https://dbdiagram.io/home)

### User table
- should be used to track the users mmr and link them to match history
### Match History
- A record of matches once they've been reported
- records players on each team
- which team won or lost

## Post Team Selection

### Displaying The Match
- once teams are made the bot should display the teams @ing each member
- it should also list the match ID for convince when reporting the match
- it should note a player that has been selected at random to be the host for the lobby (maybe also DM that player alerting them)
- it should also display the game modes and maps being played, each match will either be a best of 3 or of 5 I haven't decided what's best yet

### Selecting the game modes and maps for a match
- the bot should automatically create a list of maps and modes to be played during the match
#### If Bo3
- in a best of 3 scenario the 2nd match should always be the Slayer game mode while the other two should be obj types
- no game mode or map should be repeated
#### If Bo5
- Slayer must be either the second or third game played
- Slayer must be the game 5 mode and will be the only mode repeated
- The other matches will consist of CTF, Oddball and Strongholds
- No maps should be repeated
- it should be noted that not every game mode can be played on every map for example CTF can not be played on Streets

### After Match Generation
- Two voice channels should be generated for the match, one for each team
- voice channels should be deleted once the match has been reported

