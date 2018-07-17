## Managing Data
### Exporting Results
1. [Log into JATOS](167.99.177.178/jatos/login) **TODO: Change to actual domain when production's up
1. Select the study you are interested in (MusicLang - English Native or MusicLang - Mandarin Native) on the left sidebar
1. Participant Questionaire/Consent Forms and Results are stored in separate components, and are connected only by ID numbers assigned by JATOS.
1. Press "Results" in the Questionaire row to list all the runs of the component.
1. Press either "Export All" or "Export Selected", saving the file with the [.json](https://json.org/) extension.
1. Repeat the last two steps for MusicLangEng or MusicLangMand.

### Formatting & Reading Results

1. Make sure you have a text editor that supports plugins, such as [Visual Studio Code](https://code.visualstudio.com/).
1. Make sure you have a JSON pretty-printer plugin installed. For Visual Studio Code, Beautify by HookyQR is a good choice.
1. Open up the .json file(s) you downloaded in Visual Studio Code.
1. Before prettifying, the files will be quite hard to read. As an example, your file(s) should look something like this:

`"100":[{...}]`

`"101": [{...}]`

`"102": [{...}]`

5. The files that JATOS provides are not _quite_ in JSON format. To make them comply, we have to do three things:
6. At the beginning of the file, add `{`
7. At the end of the file, add `}`
8. At the end of each line (aside from the last one) add `,`
9. As an example, if we had a file like the one in 10, we would need to change it to:

`{"100":[{...}],`

`"101": [{...}],`

`"102": [{...}]}`

10. Once the files are in proper JSON, we can prettify them to make them readable. Simply press F1, type `Beautify file`, and press enter. the file should now be readable.

### Deleting Invalid Results
### Backing Up Data
## Managing Experiments
### Creating Experiments
### Ending Experiments
### Limiting Participation
## Managing Participants
### Paying Participants
### Checking for Participant Validity
## Custom Plugins
### binary-audio.js
### gender-info.js
### language-info.js
### multi-choice.js
### music-info.js
### passage-highlight.js
### survey-yes-no.js
## Modified Plugins
### instructions.js
### survey-multi-choice.js
### survey-text-custom.js
