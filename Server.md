# Server Requirements
## Location 
MusicLang must be stored on a Canadian server, as per ethics requirements. MusicLang currently resides on linguistics.arts.sfu.ca
## OS
MusicLang has been tested on [Ubuntu 14.04.03 LTS](https://www.ubuntu.com/server). 
## Packages
MusicLang requires installations of:
* [Apache Web Server](https://httpd.apache.org/)
* [JATOS](http://www.jatos.org/Installation.html)
* [openjdk-7-jre](http://openjdk.java.net/install/)
# Server Maintenance
## Accessing the Server

### Learning Linux
It is crucial that you familiarize yourself with basic Linux commands before attempting to access the server. A Linux server can be accidentally brought down with just a command or two. *****TODO: Update once sudoer status of langdev is known.**** Tutorials are available from DigitalOcean's website:
* [An Introduction to the Linux Terminal](https://www.digitalocean.com/community/tutorials/an-introduction-to-the-linux-terminal)
* [Basic Linux Navigation and File Management](https://www.digitalocean.com/community/tutorials/basic-linux-navigation-and-file-management)
### SSH
MusicLang resides on linguistics.arts.sfu.ca, which is accessible by [SSHing](https://www.digitalocean.com/community/tutorials/ssh-essentials-working-with-ssh-servers-clients-and-keys) langdev@linguistics.arts.sfu.ca. If you are attempting to access the server off campus, you will need to SSH into the gateway server, gate1.its.sfu.ca with the langdev credentials, then ssh into linguistics.arts.sfu.ca from there.
## Updating Server
* It will occasionally be necessary to run updates on the server, once or twice a month should suffice. 
* Access the server and run `apt-get update`.
## JATOS
Roughly once a month, check [the JATOS release page](https://github.com/JATOS/JATOS/releases) to see if a new version has been released. If there has been, read the changelog to ensure it will not break compatibility with our server. If it does not seem to break compatibility, first make a backup of the data and run the update according to [these instructions](http://www.jatos.org/Updating-a-JATOS-server-installation.html).

## jsPsych
Roughly once a month, check [the jsPsych release page](https://github.com/jspsych/jsPsych/releases) to see if a new version has been released. If under "New features" or "Bug fixes", there is anything that seems pertinent, proceed with an update:

1. Note the version number. It should be in the format `jspsych-6.X.Y` where x and y are numbers. In the following steps, replace `X` and `Y` with the correct numbers.
2. Download the zip file from the release page to the server, naming it `jspsych-6.X.Y.zip`.
3. Unzip it and rename the new folder that was inside `jspsych-6.X.Y`.
4. Place the folder in `~/MusicLang/study_assets_root/shared_assets/`
5. There will already be another folder in the directory beginning with `jspsych-6.`, do not delete it yet. 
6. In the following files, replace the A and B in the line `<script src="/study_assets/musiclang_engnat/shared_assets/jspsych-6.A.B/jspsych.js"></script>` with X and Y: 
* `~/MusicLang/study_assets_root/musiclang_engnat/questionaire.html`
* `~/MusicLang/study_assets_root/musiclang_engnat/eng-nat.html`
* `~/MusicLang/study_assets_root/musiclang_mannat/questionaire.html`
* `~/MusicLang/study_assets_root/musiclang_mannat/man-nat.html`
7. Now, check to see if you can still run the experiments. If so, go ahead and delete the old folder that began with `jspsych-6.`.
## Web Server
*****TODO: Update once webserver is live.****