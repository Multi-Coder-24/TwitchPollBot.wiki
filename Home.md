# TwitchPollBot by Multicoder
## Release Version: 3.1.0
## **Version 4.0.0 Will be uploaded once the new setup wiki pages have been created. Version 3.1.0 Remains the current available build**
You will need to extract the zip file to a folder on your PC

### How to setup the app
* Extract the zip file into a folder of your choice
* To launch the app you need to open the bin folder and run TwitchPollBot either using the .bat or in your shell like a .sh file
* When you launch the app it will run an update check to make sure you have the latest version, if it finds an update the app will download the zip file
and place it into your user home folder. If there are no updates you will be told that the application is up to date
* When you first launch the app, it will send a message in the console window letting you know that the config file has been created.
* You will need to edit the config file which is saved in your user home folder as pollbot.toml

_Please note: Because this app sends messages in the chat please ensure you have both chat:read and chat:edit scopes selected when obtaining your client ID
  and Access Token._
* Copy both your Access Token and Client ID, open the toml file and change the username to be equal to your username in all lowercase
* Paste your client ID in the ClientID field and then paste your Access Token in the ClientSecret field.
* You can change the votePrefix to be whatever you wish.
* **DO NOT CHANGE THE VERSION FIELD AS THIS WILL CAUSE THE APP TO BREAK**
* You can now change the presets to be whatever you wish. Make sure you keep each entry seperated by a single comma only.
* Save the toml file and then re-launch the app using the .bat or in your shell

### How to use the app
1. You will notice there are a few fields and buttons
2. On the right hand side is the votes list where all of the options are shown with a comma then the number of votes
3. We have added a Send Instruction Message button, This will send a message advising chat on how to vote

**For Preset Lists use the following**
* Click the preset button corresponding to the list you saved in the toml
* Enter the poll duration (in seconds) in the Duration field
* Click Start and let your viewers vote, a start message will be sent in chat.
* Once the poll has ended the Winning option will be shown to you, a chat message will be sent stating the poll has ended
* Click on OK on the pop-up which will then cause a message in chat announcing the winner/s
* Click on Reset to reset the votes ready for the next poll

**For Custom Lists use the following**
* Type the name of the option in the Name field and click on Add Option
* Repeat for each of the remaining options
* Enter the poll duration (in seconds) in the Duration field.
* Click start and let your viewers vote.
* Once the poll has ended the Winning option will be shown to you, a chat message will be sent stating the poll has ended
* Click on OK on the pop-up which will then cause a message in chat announcing the winner/s
* Click on Reset to reset the votes ready for the next poll

**To Use The RNG Function**
* Enter The Maximum Number in the To Field.
* Click Generate Random
* The Random Number will be displayed in a pop-up

I sincerely hope you enjoy and are able to make use of this simple app.
Multicoder
  

