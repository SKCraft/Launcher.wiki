Start the creator tools by running the *-all.jar* file in `creator-tools/build/libs/`. You need Java 8+ at least to use the creator tools (unlike the launcher).

If it launched correctly, you should see:

![Welcome Dialog](http://i.imgur.com/Xuhmd26.png)

The right side will list recent workspaces, but you should start with an empty list.

## Create a Workspace

Choose "New Workspace" and pick a new, empty folder to start making modpacks.

You should be greeted with:

![Pack Manager](http://i.imgur.com/4VwhTvy.png)

## Create a New Modpack

1. Click "New Pack"
2. Enter a name for your modpack. The name needs to be a valid folder name, so avoid special characters like slashes and such.
3. Enter an optional title, which overrides the name field when displaying the modpack's name.
4. Enter a Minecraft version such as `1.7.10` or `1.8.1`.

### Explanation of Tabs

* **Launch:** Lets you add additional Java flags, one per line.
* **User Files:** List files that you don't want the launcher to replace if they already exist on the client (note: when a modpack is first installed, no files exist, so you can use this to "pre-load" settings or minimap waypoints).
* **Optional Features:** This tab lets you configure sets of files that can be turned on or off by the user. This is further explained in [[Optional Files]].

## Adding Mods

Select your new modpack and then click "Open" to reveal the folder for your modpack.

1. Put Forge and LiteLoader **installers** (NOT universal .jars) into the `loaders/` folder.
2. Everything else, like configuration and mods go into the `src/` folder. It's structured like Minecraft's folder:
	* Mods go into `src/mods`
	* Config files go into `src/config`
	* Basically anything you put into `src/` will end up on the client or server

![Loaders](http://i.imgur.com/jmaINfZ.png)

If you ever need examples, check the `sample-files` folder from the launcher download to see example (but fake) modpacks.

### Client and Server Files

The launcher handles both server and client modpacks, so you need to mark files as client-only and server-only when appropriate. (If you don't plan to use the server deployment features, then you don't have to bother with this.)

Whenever you want to make a mod or file client-only, make a new `_CLIENT` folder in the same folder and move the file into `_CLIENT`. The `_CLIENT` folder will **not** exist in the final output.

Same for server-only files, except use `_SERVER`.

In the sample project, you will find a _CLIENT and _SERVER used throughout.

![_CLIENT and _SERVER Example](http://i.imgur.com/NCuKaGg.png)

### Download from a Custom URL

If you have some mod that you want to have the launcher download from a custom URL (other than your website), you can create a ".url.txt" file alongside the .jar, as illustrated below.

![Custom URL](http://i.imgur.com/Jif53Nc.png)

In the file, you'd put the URL:

![URL](http://i.imgur.com/o9x2aV2.png)

You may want to do this if the mod author asks you to redirect downloads to his or her own site, as it may record statistics.

**Note:** You need to make sure that the .jar that you have is the exact same version as the one at the URL, otherwise the launcher may keep redownloading the file because it thinks the downloaded file has been corrupted since last update.

### Optional Features

There are two ways to mark files as optional:

* Via the "Edit" dialog that you saw when you created the modpack
* By adding special text files alongside files you want to make optional

See [[Optional Features]] for an explanation of each method.

## Pre-Flight

Use "Check" to spot some mistakes that people sometimes make:

![Potential Problems Report](http://i.imgur.com/Zh1viO1.png)

## Test Run

Use the "Test" button to play your modpack.

You can adjust the test launcher's options under the "Test" menu.

When you test your modpack, it does not affect your modpack source files. Any new configs go into the test launcher's folder (found within the .modpacks folder in your workspace folder).

## Build

After you're satisfied with your modpack, you will have to run your modpack through the build tool so it can generate the files you will actually upload to your website or copy to Dropbox.

Note that you can build your modpacks via [[Command Line Tools]] too, which is the preferred way for "more professional" setups.

To use the GUI, click "Build" and you should see:

![Build Dialog](http://i.imgur.com/H2RQZpb.png)

* **Version:** Every time you make a new release, change the version to anything that you've never used before. It can be a number or it can be text.
* **Manifest filename:** You can use the same manifest filename for every version for your pack, or you can use a different one every time. It does not matter, although the latter lets you go through old versions more easily.
* **Output Directory:** If this is your first time doing this, you should **not** change this.

Everything will go into the `_upload` folder that's in your workspace folder. You can re-open this folder at any time conveniently from the "Build" menu.

## Generate a Package Listing

When the launcher first starts, it accesses a "package listing" file (remember when you were setting URLs in launcher.properties?) that tells the launcher what modpacks are available.

You can generate this file from within the program very easily.

Under "Build", choose "Generate packages.json" and you should see:

![Generate Package Listing](http://i.imgur.com/sQePIZf.png)

Choose the modpacks that you want to show up. The options that are available are based on:

* The .json files found in the `_upload` folder (these appear **after** you use "Build" on a modpack, so make sure you build first)
* Modpacks that you previously selected, even if their .json file in `_upload` has been deleted

It is important to note the "Package Listing Type". If you have PHP support, you can choose the PHP option which lets you set "game keys" on certain modpacks. The user has to enter these secret codes in their launcher (in the options) for the modpack to show up. Each modpack can have several secret keys assigned to them, of which only one is needed.

Using the static option will warn you that game keys won't work and any modpacks you set a secret key requirement on simply won't appear.

After you click "Generate," the correct "packages.XXXXX" file will appear in `_upload`.

## Upload Everything

Upload the contents of the `_upload` folder to your website (or Dropbox), replacing the sample files that you previously uploaded.

If you are using FTP to upload, remember to switch your client to "binary mode."

You can skip re-uploading files that already exist.

## Test in the Launcher

Finally, make sure to test your modpacks in the actual launcher.

Run the launcher (the `-all.jar` in `launcher/build/libs`) and see if your newly created modpack works.

## Making Updates

To do updates:

1. Change the files.
2. Click "Build"
3. Generate a new package listing.
4. Upload again.

## Next Steps

At this point,

* You may want to replace all the images in `launcher/src/main/resources/com/skcraft/launcher/` if you have not done so yet.
* You may want to change the name of the launcher in `launcher/src/main/resources/com/skcraft/launcher/lang/Launcher.properties` if you have not done so yet.

You can now release the launcher (the `-all.jar` in `launcher/build/libs`), but you may want to use the bootstrapper instead which can handle self-updating of the launcher. See [[Configuring-Self-Update]].