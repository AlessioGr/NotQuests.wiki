> Please note that TriggerCommand Objectives and Triggers are two entirely different things.

TriggerCommand Objective:
TriggerCommand is a type of objective which is set to completed once a special command is run (usually from console).

This can be used to integrate NotQuests with a lot of different plugins.

Example: An objective “vote for us” which should be completed once the player votes. In your vote plugin, you could then add the trigger command to the vote reward.

Then, once that command is run from the console, the TriggerCommand Objective for that player is completed (so once the player votes).

This is also very useful if you want to make special quests integrated with the “Interactions” plugin. That plugin can be used if you want to make more detailed, scripted conversations with NPCs. Be warned: that plugin has a steep learning curve.

Example on how to add a trigger command to fictional quest named “1”:
![](https://i.imgur.com/MAioIq8.png)
For that, the trigger command would be "/qa triggerObjective playervoted NoeX" - NoeX being my username.

In our vote example, if you put that command as a vote reward and the player votes, it would complete the objective. [​IMG]
![](blob:https://imgur.com/66074a6c-df81-46e1-a4be-8e4f5a6851ea)