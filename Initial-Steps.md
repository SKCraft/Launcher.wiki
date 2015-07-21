You don't need to know Java to follow these instructions.

If you ever need help during one of these steps, see [[Getting Help]].

## Requirements

The launcher is supposed to download modpacks from a website, so you need some sort of website where you can host files. It only needs to serve static files, so you don't need fancy scripting support, though having PHP is a plus.

Another option is to use [Dropbox](http://www.dropbox.com/) if you have a small group of players, but you must (1) use the "Public" folder and (2) use the URL that starts with `https://dl.dropboxusercontent.com/u/00000/` (where 00000 is your user ID, which you must obtain somehow). The "Share Folder" feature will not work because it generates unique and unpredictable URLs for every file.

## Compiling the Launcher

1. Download and install the [Java Development Kit (JDK)](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).
2. [Download the source code](https://github.com/SKCraft/Launcher/archive/master.zip) and extract it somewhere.
2. Do one of the following in the extracted folder:
    * Windows users: Double click `build.bat`
    * Linux/BSD users: Open a terminal, `cd /path/to/launcher`, and run `./build.sh`
    * Mac OS X users: Open Terminal, `cd /path/to/launcher`, and run `./build.sh`
    * Or via terminal: `./gradlew clean build`

If it worked, then you should see something like:

![Compilation in Progress](http://i.imgur.com/BiWzpS2.png)

After compilation, you will find several .jars that were just created:

* In `launcher/build/libs/` will be the launcher itself. Double clicking the file ending in "-all.jar" will open the launcher.
* In `launcher-fancy/build/libs/` will be a fancier version of the launcher. Double clicking the file ending in "-all.jar" will open the launcher.
* In `launcher-bootstrap/build/libs/` will be a "bootstrapper" program that handles self-updating and choosing the directory to store the launcher's data files. This will be covered later.
* In `build-tools/build/libs/` has GUI tools for creating modpacks. This will be explained shortly.
* In `launcher-builder/build/libs/` has command-line tools for creating modpacks. This too will be explained shortly. 

Whenever you make changes to the source code or configuration, you will have to recompile the launcher. To do that, just repeat the instructions in this section.

## Upload to Site

Now that you've successfully compiled the launcher, before we make any modpacks, let's start with some sample files. This way, we can see if your website hosting actually works and that you are able to edit the files correctly.

Find the `sample-files/upload/` folder and upload its contents to your website.

* If you are using FTP to upload, make sure to upload in "binary mode."
* If you are using Dropbox, upload somewhere to your Public folder (it can be in a subfolder).

Try visiting the following URLs, where `http://example.com` is your site instead:

* `http://example.com/news.html`
* `http://example.com/packages.json`
* `http://example.com/latest.json`

(If you are using Dropbox, remember that the links must start with `https://dl.dropboxusercontent.com/u/00000/` where 00000 is your user ID.)

![News Page Example](http://i.imgur.com/13XsSOI.png)

If you have PHP installed, try `http://example.com/packages.php` to see if it works (you'll see the same thing as packages.json). If it does, you can use packages.php whenever the tutorial tells you to use packages.json.

## Customizing the Launcher

Browse to the folder `launcher/src/main/resources/com/skcraft/launcher` and inside, you will find `launcher.properties`, several images, and some other files.

![Customization Files](http://i.imgur.com/adr5y4R.png)

You will want to replace the images at some point, but for now, open up `launcher.properties` in your favorite text editor. For Windows users, we recommend [Notepad++](http://notepad-plus-plus.org/).

Change "newsUrl," "packageListUrl", and "selfUpdateUrl" to reflect the URLs that you just tested:

```
newsUrl=http://example.com/news.html
packageListUrl=http://example.com/packages.json
selfUpdateUrl=http://example.com/latest.json
```

Remember that if you have PHP support, use "packages.php" instead of "packages.json."

## Testing the Changes

Recompile the launcher using the steps you performed previously.

After it's done, go to the folder `launcher/build/libs/` and start the launcher by double clicking the `-all.jar` file.

![Launcher Binary](http://i.imgur.com/zFaIEow.png)

If everything worked correctly, you should see "Light Modpack" and "Monster Modpack" in the launcher on the left. Double click one of the modpacks, enter your Minecraft account, and see if the game loads. 

![Launcher](http://i.imgur.com/hwWenPu.png)

This launcher version is "portable," so it stores its data files in the current folder. If you look into the `launcher/build/libs/` folder, you will find a bunch of launcher files (`accounts.dat`, `config.json`, etc.). Later on, there will be instructions on setting up a "bootstrapper" so that the launcher isn't in portable mode (unless you prefer it that way).

## Next Steps

So far, so good. Onto the next page: [[Creating Modpacks]]