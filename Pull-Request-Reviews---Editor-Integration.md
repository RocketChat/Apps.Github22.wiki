# Pull Request Reviews

One of the features which was essential to the Github Rocket.Chat App was to have the ability to review code changes from a pull request and merge the PR right from RocketChat. We were able to fetch the code changes of a PR inside modals but they lacked style, syntax highlighting and indentation, it was plane text and on different line.

To tackle the issue we have tried three approaches : 

### 1) Parse the diffs 

* The first method was to parse the diffs file provided by the github pulls API into a string.
* The github diffs have ++ and -- to show additions and deletions. It was suggested that we could add different colors to the ++ and -- lines but that was not possible due to the limitation of the apps engine. So we will be moving forward with an emoji to show case additions and deletions.
* Second issue was indentation. RC apps engine was able to parse \n as new lines but could not parse \t. The simple approach was to have a parser which add "    " (~ 4 spaces) in place of tabs and we let RC do the work for new lines.

Blocker : The `SectionBlock` will simply truncate all the white spaces before the text in each line and we loose all the indentation. Hence we tried to solve the issue using a `MultiLineInputBlock` element.

### 2) Code Editor Integration

* The second approach was to integrate a javascript like ACE inside apps engine. 
* The limitation of the apps engine UI is that we cannot add a new component as we please, the components are used from the UI kit and they are borrowed from fuselage. 
* ACE needs to run scripts on the client side but that is not possible with the current apps engine limitations.
* So, we will need to add an editor component, which uses the modules provided by ace, into fuselage and then link that with the apps engine UI kit and use it in our app. (This is a work in progress , any help will be appreciated :) )

### 3) Adding New Input Elements to Fuselage UIKit

* While displaying the PR code changes inside the `SectionBlock` element, the indentation of the code is not preserved. The `MultilineInput` elemnt preserves the indentation and can also be used a editor. It will not have proper highlighting but the indented code can be reviewed with relative ease. 
* The only problem is that the `MultilineInput` element has a small size. We aim at adding new `MultilineMediumInput` and `MultilineLargeInput` elements to  [fuselage](https://github.com/RocketChat/fuselage).
* This would enable Rocket.Chat App developers to have a larger input element in their apps. This would make it easier for users to go through large chunks of code at once instead of scrolling again and again.
* The discussion for this approach can be tracked over [here](https://github.com/RocketChat/fuselage/discussions/744).
* This would require changes in the [fuselage](https://github.com/RocketChat/fuselage/tree/develop/packages/fuselage) , [fuselage-ui-kit](https://github.com/RocketChat/fuselage/tree/develop/packages/fuselage-ui-kit) and [UIKit](https://github.com/RocketChat/fuselage/tree/develop/packages/ui-kit) packages.
* The pull request for this feature can be tracked over [here](https://github.com/RocketChat/fuselage/pull/766).
* Once the PR is merged, we will need an additional PR in the [Apps Engine](https://github.com/RocketChat/Rocket.Chat.Apps-engine) to change the parameters passed to `InputBlock` element and our new elements will be accessible just by adding additional parameters to `Input` block.

## Extending Code Editor Integration to fuselage and Apps-Engine

### 1) fuselage 

- Rocket.Chat uses React Components from the [fuselage](https://github.com/RocketChat/fuselage) package to build the user interface.
- Adding any new component to the ui-kit, requires us to add the component to [fuselage](https://github.com/RocketChat/fuselage/tree/develop/packages/fuselage).   
- We decided to go with CodeMirror to build the fuselage Code Editor Component but the component could not be built inside Rocket.Chat because of the internal module used by CodeMirror. The fuselage branch with CodeMirror can be found over [here](https://github.com/samad-yar-khan/fuselage/tree/CodeEditor).
- Finally, Ace was used to make the Code Editor component inside fuselage.
- The fuselage package with the Ace Code Editor can be found over [here](https://github.com/samad-yar-khan/fuselage/tree/CodeEditorInputAce/packages/fuselage). 

<div align="center">
    <img src="https://user-images.githubusercontent.com/70485812/188572167-27d24f96-6f75-4c4a-bcbc-ac2c30126448.png" width="650" alt="google-summer-of-code">
    <b> 
        <p>
      Adding a re-usable element component to Apps-Engine, requires us to add the component in fuselage and ui-kit packages in the fuselage, fuselage-ui-kit package in Rocket.Chat and the Apps Engine ui-kit.
        </p>
    </b>
</div>

### 2) ui-kit

- The element definition to be used by the ui-kit to use the comp