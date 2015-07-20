## What You Need to Know

These guides are written with the expectation that you have basic knowledge of using your computer but with **no** experience with Java or running command prompt.

Hopefully you also know whether your computer is Windows, Linux/BSD, or Mac OS X.

If you feel that any section is too hard to understand, please see [[Getting Help]].

## Requirements

You need to [download and install the JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html) (Java Development Kit) on your computer.

In addition, you need a website to host the modpack's files. Scripting support (PHP, Ruby, etc.) is optional, though PHP support is a plus.

If you have no website, [Dropbox](http://www.dropbox.com/) will work for small groups of friends or family, but you must (1) use the "Public" folder and (2) use the URL that starts with `https://dl.dropboxusercontent.com/u/00000/` (where 00000 is your user ID, which you must obtain somehow). The "Share Folder" feature will not work because it generates unique and unpredictable URLs for every file.

It is also recommended that you edit any files mentioned with a proper code editor. Windows users can use [Notepad++](http://notepad-plus-plus.org/), which is free and easy to use.

## Compiling the Launcher

1. Download the source code by [downloading a ZIP](https://github.com/SKCraft/Launcher/archive/master.zip) (easy) or [cloning the repository with Git](https://github.com/SKCraft/Launcher) (best for developers).
2. Open terminal or command prompt and navigate to the directory containing the source code.
	* Windows: Hold down your SHIFT key, right click the folder that contains "build.gradle", and click "Open command window here".
3. From the list below, run the appropriate command:
	* Windows: ``gradlew clean build``
	* Linux/BSD/Mac OSX: ``./gradlew clean build``

![Compilation in Progress](http://i.imgur.com/BiWzpS2.png)

If all goes well, you will find several .jars that will have been just made.

* In `launcher/build/libs/` will be the launcher itself. Try double clicking the file ending in "-all.jar" and the launcher should open.
* In `launcher-fancy/build/libs/` will be a fancier version of the launcher.
* In `launcher-builder/build/libs/` will be a tool you will use to generate modpacks. 
* In `launcher-bootstrap/build/libs/` will be the program you actually give to players to download. For now, ignore this project.

Keep terminal or command prompt open for now.

**Unable to compile the launcher?** See [[Getting Help]].

## Upload to Site

Now that you've successfully compiled the launcher, before we make any modpacks, let's start with some sample files.

Find the `sample-files/upload/` folder and upload its contents to your website.

* If you are using FTP to upload, make sure to upload in "binary mode."
* If you are using Dropbox, upload somewhere to your Public folder (it can be in a subfolder).

Try visiting the following URLs, where `http://example.com` is your site instead:

* `http://example.com/news.html`
* `http://example.com/packages.json`
* `http://example.com/latest.json`

(If you are using Dropbox, remember that the links must start with `https://dl.dropboxusercontent.com/u/00000/` where 00000 is your user ID.)

![News Page Example](http://i.imgur.com/13XsSOI.png)

Do the pages load (or ask you to download)? If good, continue on.

**Do you have PHP on the server?** Try `http://example.com/packages.php` to see if it works. How do you tell? It should **not** ask you to download a file, nor should it show `<?php` in your browser. You strictly don't need PHP — it just means one less file to edit later.

**Unable to make the sample files load on your website?** See [[Getting Help]].

## Customizing the Launcher

Browse to the folder `launcher/src/main/resources/com/skcraft/launcher` and inside, you will find `launcher.properties`, several images, and some other files.

![Customization Files](http://i.imgur.com/adr5y4R.png)

You will want to replace the images at some point, but for now, open up `launcher.properties` in your favorite text editor. For Windows users, we recommend [Notepad++](http://notepad-plus-plus.org/).

Change "newsUrl," "packageListUrl", and "selfUpdateUrl" to reflect the URL to the files that you uploaded earlier, as illustrated below:

```
newsUrl=http://example.com/news.html
packageListUrl=http://example.com/packages.json
selfUpdateUrl=http://example.com/latest.json
```

**Do you have PHP on the server?** If you do, use "packages.php" instead of "packages.json."

**Can't find the files?** See [[Getting Help]].

## Testing the Changes

Recompile the launcher in your command prompt/terminal (by running `gradlew clean build`).

After it's done, go to the folder `launcher/build/libs/` and start the launcher by double clicking the `-all.jar` file.

![Launcher Binary](http://i.imgur.com/zFaIEow.png)

If everything worked correctly, you should see "Light Modpack" and "Monster Modpack" in the launcher on the left. Double click one of the modpacks, enter your Minecraft account, and see if the game loads. 

**Get a 'you don't own Minecraft' message?** A few people have gotten this, but it's usually because of an incorrect login email address or password. If you are 100% sure that you have the right login, [report a bug](https://github.com/SKCraft/Launcher/issues).

![Launcher](http://i.imgur.com/hwWenPu.png)

If you view the `launcher/build/libs/` folder now, you will find a bunch of launcher files (`accounts.dat`, `config.json`, etc.). This is because the launcher, without a separate "bootstrapper," uses the current folder to store data. Later on, we will set up the bootstrap program to fix this (unless you like it like it is).

![Extra Files](http://i.imgur.com/xIddb4R.png)

**Doesn't work?** See [[Getting Help]].

## Next Steps

So far, so good. Onto the next page: [[Creating Modpacks]]