# Commands
You can add/edit/delete commands with the buttons visible. A command is the word or multiple Words you want to say to trigger the assigned actions. Commands that are assigned to a specific avatar will not show up unless you wear that avatar.

**Voice Phrase** Define what should trigger the command, depends on the InSentence toggle in the main menu.  
### InSentence disabled:

If you enter "test", the command will be triggered when test is said outside a sentence. 
You can also do "test/hat/cap enable" which will trigger the command when either "test", "hat" or "cap enable" is said.

In this mode, the command only toggles when the following is said: "(pause) cap enable (pause)" 
It won't trigger if you say "...haha, look what I can do. cap enable (pause)"

### InSentence enabled

If you enter "enable hat", the command will be triggered when "enable" and "hat" are said in a sentence. The condition to a successful execution is that every word split by a space is present in a sentence. You can also do "enable/spawn hat/cap" which interprets the slashes as an OR and the spaces as a AND. So it checks if ("enable" OR "spawn") AND ("hat" OR "cap") are in a sentence. 

Hint: For example, "spawn" and "spawning" are not the same word. So if you say "look at my hat spawning", it won't trigger. You need to add Word variations you want as trigger, so you could set the command sentence as: "enable/spawn/spawning hat/cap"

### Global/Avatar
Global/Avatar-specific will make the command execute either always, or only when wearing the avatar you are wearing at the time of creation/editing.

### Actions

When a command word/sentence is heard, the associated actions will be executed.
Check actions for a tutorial.