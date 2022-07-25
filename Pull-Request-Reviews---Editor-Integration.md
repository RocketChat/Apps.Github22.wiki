# Pull Request Reviews

One of the features which was essential to the Github Rocket.Chat App was to have the ability to review code changes from a pull request and merge the PR right from RocketChat. We were able to fetch the code changes of a PR inside modals but they lacked style, syntax highlighting and indentation, it was plane text and on different line.

To tackle the issue we have tried three approaches : 

## 1) Parse the diffs 

* The first method was to parse the diffs file provided by the github pulls API into a string.
* The github diffs have ++ and -- to show additions and deletions. It was suggested that we could add different colors to the ++ and -- lines but that was not possible due to the limitation of the apps engine. So we will be moving forward with an emoji to show case additions and deletions.
* Second issue was indentation. RC apps engine was able to parse \n as new lines but could not parse \t. The simple approach was to have a parser which add "    " (~ 4 spaces) in place of tabs and we let RC do the work for new lines.

Blocker : The `SectionBlock` will simply truncate all the white spaces before the text in each line and we loose all the indentation. Hence we tried to solve the issue using a `MultiLineInputBlock` element.

## 2) Code Editor Integration

* The second approach was to integrate a javascript like ACE inside apps engine. 
* The limitation of the apps engine UI is that we add a new component as we please, the components are used from the UI kit and they are borrowed from fuselage. 
* ACE needs to run scripts on the client side but that is not possible with the current apps engine limitations.
* So, we will need to add an editor component, which uses the modules provided by ace, into fuselage and then link that with the apps engine UI kit and use it in our app. (This is a work in progress , any help will be appreciated :) )

## 3) Adding New Input Elements to Fuselage UIKit

* While displaying the PR code changes inside the `SectionBlock` element, the indentation of the code is not preserved. The `MultilineInput` elemnt preserves the indentation and can also be used a editor. It will not have proper highlighting but the indented code can be reviewed with relative ease. 
* The only problem is that the `MultilineInput` element has a small size. We aim at adding new `MultilineMediumInput` and `MultilineLargeInput` elements to  [fuselage](https://github.com/RocketChat/fuselage).
* This would enable Rocket.Chat App developers to have a larger input element in their apps. This would make it easier for users to go through large chunks of code at once instead of scrolling again and again.
* The discussion for this approach can be tracked over [here](https://github.com/RocketChat/fuselage/discussions/744).
* This would require changes in the [fuselage](https://github.com/RocketChat/fuselage/tree/develop/packages/fuselage) , [fuselage-ui-kit](https://github.com/RocketChat/fuselage/tree/develop/packages/fuselage-ui-kit) and [UIKit](https://github.com/RocketChat/fuselage/tree/develop/packages/ui-kit) packages.
* The pull request for this feature can be tracked over [here](https://github.com/RocketChat/fuselage/pull/766).
* Once the PR is merged, we will need an additional PR in the [Apps Engine](https://github.com/RocketChat/Rocket.Chat.Apps-engine) to change the parameters passed to `InputBlock` element and our new elements will be accessible just by adding additional parameters to `Input` block.