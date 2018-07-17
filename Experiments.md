## Managing Data
### Exporting Results
1. Make sure you have a text editor that supports plugins, such as [Visual Studio Code](https://code.visualstudio.com/).
2. Make sure you have a JSON pretty-printer plugin installed. For Visual Studio Code, Beautify by HookyQR is a good choice.
3. [Log into JATOS](167.99.177.178/jatos/login) **TODO: Change to actual domain when production's up
4. Select the study you are interested in (MusicLang - English Native or MusicLang - Mandarin Native) on the left sidebar
5. Participant Questionaire/Consent Forms and Results are stored in separate components, and are connected only by ID numbers assigned by JATOS.
6. Press "Results" in the Questionaire row to list all the runs of the component.
7. Press either "Export All" or "Export Selected", saving the file with the [.json](https://json.org/) extension.
8. Repeat the last two steps for MusicLangEng or MusicLangMand.
9. Open up the .json file(s) you downloaded in Visual Studio Code.
10. Before prettifying, the files will be quite hard to read. As an example, your file(s) should look something like this:
`"51":[{"rt":2849,"trial_type":"instructions","trial_index":0,"time_elapsed":2853},{"rt":1932,"interested_in_future_exps":{"Can we contact you for future studies?":true},"trial_type":"survey-yes-no","trial_index":1,"time_elapsed":4788},{"rt":14339,"Contact":{"Surname":"Doe ","First Name":"John","Phone Number":"6046046004","Email":"johndoe@sfu.ca"},"trial_type":"survey-text-custom","trial_index":2,"time_elapsed":19129},{"rt":3007,"Personal":{"Age":"24","If you have any hearing problems, learning disorders or language disorders, please specify.<br>For example: aphaisia, dyslexia, hearing impairment, ADHD, etc.":""},"trial_type":"survey-text-custom","trial_index":3,"time_elapsed":22138},{"rt":2886,"Gender":{"Gender":"male"},"trial_type":"gender-info","trial_index":4,"time_elapsed":25026},{"rt":8269,"Background":{"Birth Country":"Canada","Age of Arrival in Current Country (Enter 0 if you were born in your current country)":"0","Native Language":"english","Parent/Guardian 1's Native Language":"english","Parent/Guardian 2's Native Language":"french"},"trial_type":"survey-text-custom","trial_index":5,"time_elapsed":33298},{"rt":3350,"Language Dominance":{"Most Dominant":"english","Second Most Dominant":"french","Third Most Dominant":"spanish","Fourth Most Dominant":"","Fifth Most Dominant":""},"trial_type":"survey-text-custom","trial_index":6,"time_elapsed":36649},{"rt":3965,"Language Details":{"english":{"Starting Age":"0","Years Learned":"24"},"french":{"Starting Age":"0","Years Learned":"24"},"spanish":{"Starting Age":"12","Years Learned":"12"}},"languages":[],"trial_type":"language-info","trial_index":7,"time_elapsed":40617},{"rt":2174,"Musical Background":{"Have you played an instrument, sung in a group, or studied music?":false},"trial_type":"survey-yes-no","trial_index":8,"time_elapsed":42792},{"trial_type":"music-info","trial_index":9,"time_elapsed":42793}]
"52":[{"rt":2849,"trial_type":"instructions","trial_index":0,"time_elapsed":2853},{"rt":1932,"interested_in_future_exps":{"Can we contact you for future studies?":true},"trial_type":"survey-yes-no","trial_index":1,"time_elapsed":4788},{"rt":14339,"Contact":{"Surname":"Doe ","First Name":"John","Phone Number":"6046046004","Email":"johndoe@sfu.ca"},"trial_type":"survey-text-custom","trial_index":2,"time_elapsed":19129},{"rt":3007,"Personal":{"Age":"24","If you have any hearing problems, learning disorders or language disorders, please specify.<br>For example: aphaisia, dyslexia, hearing impairment, ADHD, etc.":""},"trial_type":"survey-text-custom","trial_index":3,"time_elapsed":22138},{"rt":2886,"Gender":{"Gender":"male"},"trial_type":"gender-info","trial_index":4,"time_elapsed":25026},{"rt":8269,"Background":{"Birth Country":"Canada","Age of Arrival in Current Country (Enter 0 if you were born in your current country)":"0","Native Language":"english","Parent/Guardian 1's Native Language":"english","Parent/Guardian 2's Native Language":"french"},"trial_type":"survey-text-custom","trial_index":5,"time_elapsed":33298},{"rt":3350,"Language Dominance":{"Most Dominant":"english","Second Most Dominant":"french","Third Most Dominant":"spanish","Fourth Most Dominant":"","Fifth Most Dominant":""},"trial_type":"survey-text-custom","trial_index":6,"time_elapsed":36649},{"rt":3965,"Language Details":{"english":{"Starting Age":"0","Years Learned":"24"},"french":{"Starting Age":"0","Years Learned":"24"},"spanish":{"Starting Age":"12","Years Learned":"12"}},"languages":[],"trial_type":"language-info","trial_index":7,"time_elapsed":40617},{"rt":2174,"Musical Background":{"Have you played an instrument, sung in a group, or studied music?":false},"trial_type":"survey-yes-no","trial_index":8,"time_elapsed":42792},{"trial_type":"music-info","trial_index":9,"time_elapsed":42793}]`
11. The files that JATOS provides are not _quite_ in JSON format. To make them comply, we have to do a couple of things:
12. At the beginning of the file, add `{`
13. At the end of the file, add `}`
14. At the end of each line (aside from the last one) add `,`
15. As an example, if we had: 
`
"100":[{...}] 

"101": [{...}]
`
we would need to change it to:
`
{"100":[{...}],

"101": [{...}]}
`


### Formatting & Reading Results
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
