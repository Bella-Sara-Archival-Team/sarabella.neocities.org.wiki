## Want to Join the Archival Team ?
If you are a developer willing to help us, no matter your experience or level, you are more than welcome! Please contact either @gridloch01 or @singala on Discord to get added to the Discord development group and the github organisation. We are also more than happy to help if you are a beginner at coding and need a bit of help learning to code.


## How to Help
As devs, there are three main things that you can do to help:
* Improve the website itself
* Fix the .swf files we have to make them work correctly on the neocities site
* Recreate lost or badly broken games

To set up the dev environment, we recommend cloning the repo and then opening the `public` folder in [VSCode](https://code.visualstudio.com/). From there, you can use an extension like [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) to start up a local server. The site uses standard HTML, CSS and Javascript, but makes use of [Ruffle](https://ruffle.rs/) and [Phaser](https://phaser.io/) for most of the games, both of which need the site running as a server to work as intended.


### Improving the website itself
The website itself is set up with standard HTML, CSS and Javascript. It uses the localstorage to handle a fake user system with saved data (like highscores, language, etc.). 

While there aren't any particular improvements in the works for the website right now, you are totally free to update any of the existing systems, or add new ones and do a PR with those.


### Fixing .swf files
Thanks to the Wayback Machine and cache dumping, we have been able to get our hands on quite a few of the original .swf flash files from the website. While some of them work fine right away, others have more issues and need a bit of editing to get working again. Some files also need updating to link them to the website's localisation system, and/or to the save system. To open and update all those .swf files, we usually use [JPEXS](https://github.com/jindrapetrik/jpexs-decompiler), and [Ruffle](https://ruffle.rs/) is used to run the files on the public site.

Cached and archived files are mostly available here : https://github.com/orgs/Bella-Sara-Archival-Team/repositories. However, some are being kept outside of Github for the privacy of those who dumped their cache. If you wish to know if we have certain file or want to work on a file that isn't in the repository, please contact @gridloch01 or @singala on Discord and we'll check if we have it archived anywhere.

A very common issue we run into is that many files are unable to work without a link to the WSDL api the old website used. To help override those WSDL functions, you can check the following repo, which contains the original WSDL documentation : https://github.com/Bella-Sara-Archival-Team/besawsdldoc 

Unfortunately, git doesn't register flash files in a way that allows us to easily see or revert changes if needed, so please remember to create or update the "changelog.txt" file for the flash games you modify .swf files for. Any PR without the changelog updated when it comes to a .swf file won't be able to be accepted. 

If you have any doubts, you can check the existing flash games that have been fixed here: https://github.com/Bella-Sara-Archival-Team/sarabella.neocities.org/tree/main/public/flash


### Recreating Games
For some games, we either do not yet have enough of original files to restore the game, or the files we do have are badly broken and difficult to restore directly, and so they are chosen for recreation instead.

To help keep coding simple and to keep the feel of the old Flash games, we have been using Phaser, which is a javascript game framework. You can find Phaser's documentation here: [Phaser - Getting Started](https://docs.phaser.io/phaser/getting-started/what-is-phaser), and the examples here: [Phaser Examples - v3.85.0](https://phaser.io/examples/v3.85.0). If you have any doubts on how to implement it, please check the existing Phaser recreated games available on the website : https://github.com/Bella-Sara-Archival-Team/sarabella.neocities.org/tree/main/public/phasergames

For some games, we also have the .swf files which means you can export the original sprites and audio from the flash files themselves, using [JPEXS](https://github.com/jindrapetrik/jpexs-decompiler). Other games that we do not have the original files for are usually recreated from screenshots and videos.

For more complicated sprites, [Leshy SpriteSheet Tool](https://www.leshylabs.com/apps/sstool/) (with the sprite map set to JSON) can be used to create sprite sheets from a set of images. [Spine](https://en.esotericsoftware.com/spine-in-depth) is also used for many of the sprites, since it supports rigging, skins and other features that work well for flash style animation and game object. Note that the Spine program (for making the sprites) IS a paid program, but the [runtimes](https://en.esotericsoftware.com/spine-phaser) (for the code side of things) are free to use, so please ask @gridloch01 or @singala if a sprite is more complicated (e.g. has many frames, layers or variations) and you don't have Spine, and we can see about making the sprite for you to use.


## Project Organization
### Folder structure
The general folder structure of the website is as such:

public
* credits : Handle all the credits data
* flash : Handle all the flash games we fixed, or are in the process of fixing
* images : Handle the common images like for example the horse cards images
* localization : Handle the localised files for the website itself. It does NOT contain the ones for the games, which are in each game's folder
* media/horses : Handles the swf horse files for Art Studio (may be moved in the future)
* phasergames : Handles all the recreated phaser games
* ruffle : Keeps a version of ruffle directly in the website to avoid issues
* other files : Handles common aspects of the website, like for example the user system, the save system, localisation system, play page or styling

### Branch Structure
The public branch is the "main" branch, and we also have a "develop" branch which contains the next update that will be pushed to "main". Both of these branches should be kept in a working state, and any work in progress code/features should be kept in a feature branch until it is ready to go on the public state. Pushing to the "main" branch will update the website automatically via GitHub actions, so please create PRs going to "develop" and not "main" to prevent any accidents.

For the other "feature" branches, the name format is the following: "KAN-XXX-name" where "XXX" is the ticket number in the [Github related project](https://github.com/orgs/Bella-Sara-Archival-Team/projects), and "name" is an explicit name of what the branch is about. To have access to the Jira, please contact either @gridloch01 or @singala on Discord with your email address to get added. 
If you do a PR on a branch from a fork without having access to the Jira, do not worry about the "KAN-XXX" part but please try to keep an explicit name for your branch to make the review easier.