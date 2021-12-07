# Feature List
A collection of desired features
- I refence mmr a few times in this doc, that is if we decide the make a proper mmr for this version of the bot, if not we can replace that with each players W/L ratio or something of the sort

## Commands

### !q Command
- User should be able to type !q or a similar command to be entered into a queue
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
### !cancel - admin only
- cancel command takes in a match ID parameter for a match that has not been reported yet and then removes that match from match history
### !active
- displays the match IDs for all active matches (meaning those where teams have been selected but the results have not been repoted)
### !report
- takes in two arguments; The match ID and W or L to denote if the reporting user and his team lost or won the match
- a reported game should no longer be considered active
- once a game is reported each players mmr should be adjusted accordingly
### !leaderboard
- should display the current leader board either as a discord message or a generated webpage (could be restricted to only the top 20 user or sofor a discord message)
