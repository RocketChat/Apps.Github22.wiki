# Pull Request Reviews

One of the features which was essential to the Github Rocket.Chat App was to have the ability to review code changes from a pull request and merge the PR right from RocketChat. We were able to fetch the code changes of a PR inside modals but they lacked style, syntax highlighting and indentation, it was plane text and on different line.

To tackle the issue we had two approaches : 

## 1) Parse the diffs 

* The first method was to parse the diffs file provided by the github pulls API into a string.
* The github diffs have ++ and -- to show additions and deletions. It was suggested that we could add different colors to the ++ and -- lines but that was not possible due to the limitation of the apps engine. So we will be moving forward with an emoji to show case additions and deletions.
* Second issue was indentation. RC apps engine was able to parse \n as new lines but could not parse \t. The simple approach was to have a parser which add "    " (~ 4 spaces) in place of tabs and we let RC do the work for new lines.

## 2) Code Editor Intigration

* The second approach was to integrate a javascript like ACE inside apps engine. 
* The limitation of the apps engine UI is that we add a new component as we please, the components are used from the UI kit and they are borrowed from fuselage. 
* ACE needs to run scripts on the client side but that is not possible with the current apps engine limitatons.
* So, we will need to add an editor component, which uses the modules provided by ace, into fuselage and then link that with the apps engine UI kit and use it in our app. (This is a work in progress , any help will be appreciated :) )

