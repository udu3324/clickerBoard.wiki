![enter image description here](https://i.imgur.com/tltZxOY.png)
# clickerCounter
clickerCounter is a counter that counts your left-clicks and spacebar keystrokes. Each keystroke adds 1 to the score and will show.
## clickerCounter Score Label
The clickerCounter score label displays the score you currently have.         
## clickerCounter Button
The clickerCounter button is pre-selected and you can press spacebar to make the counter go up. Another way to trigger the clickerCounter Button is to left click on it and it will make the counter go up as well. 
## clickerReset Button
The clickerReset button is a way to reset the counter. When pressed, the score is cleared and the highest score is updated if the score was bigger than the highest score. This will also save in clickerConfig.txt
### clickerReset Auto-Save
clickerReset has a auto save function where it saves the newest high score in clickerSaves.txt. This feature is togglable in clickerConfig. The following string below is what will be saved in clickerSaves.txt.

> "# clickerCounter \n"         
> "> User has scored a new high score of " + save.highestCount0 + " points. \n"            
> "\n"      
      
## Highest Score Label
The highest score label displays the highest score scored in clickerCounter.        