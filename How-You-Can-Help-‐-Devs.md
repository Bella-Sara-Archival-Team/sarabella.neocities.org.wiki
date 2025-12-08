# How to help
As devs, there are three main things that you can do to help:
* Improve the website itself
* Fix the .swf files we have to make them work correctly
* Recreating lost or badly broken games using Phaser

## Improving the website itself
The website itself is setup with standard HTML, CSS and Javascript. It uses the localstorage to handle a fake user system with saved data (like highscores, language, etc.). 

While there isn't any particular improvement in the work for the website right now, you are totally free to update any of the existing systems, or add new ones and do a PR with those.

## Fixing .swf files
Through the Wayback Machine and cached files found, we were able to get our hands on some of the original .swf flash files of the website. While some of them work fine right away, some have more issues and need some code overrides to be able to work without a link to the WSDL api the old website used. To help override those functions, you can check the following repo, which contains the original WSDL documentation : https://github.com/Bella-Sara-Archival-Team/besawsdldoc
Another reason for updating .swf files is to link them to the website's localisation system, and/or to the save system. 

To open and update all those .swf files, we usually use [JPEXS](https://github.com/jindrapetrik/jpexs-decompiler). 

Please remember to create or update the "changelog.txt" file for each of the flash game if you do modifications on one, as git doesn't register them in a way that allows us to easily see or revert them if needed. Any PR without the changelog updated when it comes to a .swf file won't be able to be accepted. 

If you have any doubts, you can check the existing flash games fixed here: https://github.com/Bella-Sara-Archival-Team/sarabella.neocities.org/tree/main/public/flash

Cached and archived files are mostly available here : https://github.com/orgs/Bella-Sara-Archival-Team/repositories. Some are being kept outside of Github for privacy reasons. If you wish to know/work on a .swf file that isn't in the repository, please contact @gridloch01 or @singala on Discord and we'll check if we have the file somewhere.

## Recreating games with Phaser
To keep the feel of the old Flash games, we decided to go with Phaser to recreate the ones we either don't have a .swf file off, or the ones that are too complicated or broken to fix.
You can find Phaser's documentation here: https://docs.phaser.io/phaser/getting-started/what-is-phaser, and the examples here: https://phaser.io/examples/v3.85.0

If you have any doubts on how to implement it, please check the existing Phaser recreated games available on the website : https://github.com/Bella-Sara-Archival-Team/sarabella.neocities.org/tree/main/public/phasergames

Depending on the games, we may or may not have the .swf files. If we do have them though, it means you can export sprites and audio from the flash files themselves, using [JPEXS](https://github.com/jindrapetrik/jpexs-decompiler).

# How is the project organized
## The Folder structure
The general folder structure of the website is as such:
* credits : Handle all the credits data
* flash : Handle all the flash games we fixed, or are in the process of fixing
* images : Handle the common images like for example the horse cards images
* localization : Handle the localised files for the website itself. It does NOT contain the ones for the games, which are in each game's folder
* media/horses : Handles the swf horse files for Art Studio (may be moved in the future)
* phasergames : Handles all the recreated phaser games
* ruffle : Keeps a version of ruffle directly in the website to avoid issues
* other files : Handles common aspects of the website, like for example the user system, the save system, localisation system, play page or styling

## The branch structure
The public branch is the "main" branch, and we also have a "develop" branch which contains the next update that will be pushed to "main". Both of these branches should be kept in a working state, and any work in progress code/features should be kept in a feature branch until it is ready to go on the public state. Pushing to the "main" branch will update the website automatically via GitHub actions, so please create PRs going to "develop" and not "main" to prevent any accidents.

For the other "feature" branches, the name format is the following: "KAN-XXX-name" where "XXX" is the ticket number in the [Github related project](https://github.com/orgs/Bella-Sara-Archival-Team/projects), and "name" is an explicit name of what the branch is about. To have access to the Jira, please contact either @gridloch01 or @singala on Discord with your email address to get added. 
If you do a PR on a branch from a fork without having access to the Jira, do not worry about the "KAN-XXX" part but please try to keep an explicit name for your branch to make the review easier.

# How to be part of the Bella Sara Archival Team ?
If you are a developer willing to help us, no matter your experience or level, you are more than welcome! Please contact either @gridloch01 or @singala on Discord to get added to the Discord development group and the github organisation. We are also more than happy to help if you are a beginner at coding and need a bit of help learning to code.