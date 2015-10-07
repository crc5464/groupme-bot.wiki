**TO DO LIST**
* Add a setup.py to place path to groupme-bot in the environment which can be read by the bot
* Change all references of '..' in relation to paths in the code to this new environment variable
* Change admin list to read from text file in assets
* Change admin list to use user id instead of the name
* Completely re-write stats.py
* Encapsulate dota.py into a class structure where each instance is a full match
* Save data for all players in the match instead of just requesting player
* Decoders for the tower status number 
* Work on being able to get league matches by a new command
* <strike>Implement a scheduler where the bot will execute commands after a certain amount of time</strike>
* Implement a weather module where you can command the bot to get the weather from your current location
* Enter timer commands without the quotes
* Fix the timer commands to work with seconds
* If a command is passed to the timer it should just execute the command not say the command then execute it
