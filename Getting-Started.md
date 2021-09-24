After installing the plugin, get started by making your first Quest. There are 2 types of commands: `/q` for the Quest user commands and `/qa` for the admin commands, which we will use to create the quest!

To create your first quest type: `/qa create <Quest Name>`

## Editing your Quests
After creating the Quest, you need to edit them in order to add functionality. You can add Objectives, Rewards, Requirements and so-called Triggers.

First, type `/qa edit <Quest Name>`. Replace `<Quest Name>` with the name of the Quest you would like to edit.

Now, this command is not done yet - but just run it anyways. It will show you all the available options of what you can edit :)



**Helpful Tip:** After each argument in any command, you can simply press enter & run command — even if the command is not finished. This will show a useful error message with a mini-tutorial and an explanation about what the heck the next argument is.

# Example Quest
Let's create an example Quest together. We'll name it _TheVirus_. First, create the Quest by typing `/qa create TheVirus`.

## Step 1: Quest Description & Display Name
Now, the initial Quest Name cannot have any spaces. However, we can give it a display name which can have spaces - and that's the name the player will actually see!
`/qa edit TheVirus displayName A Deadly Virus`

Next, we want to add a description to the Quest, which will be displayed in multiple places, for example if the player tries to preview or take the Quest:
`/qa edit TheVirus description A deadly virus has infected the people of Winterfell. You have to murder the infected villagers to prevent the virus from spreading further.`