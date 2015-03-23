The bootstrap program:

1. Downloads the launcher from your website.
2. Chooses a standard folder to store the launcher's files (in My Documents or the home folder).
3. Updates the launcher automatically.

## latest.json

One of the sample files is `latest.json`. In it, it contains a link to a **pack-compressed** version of the launcher for download, as well as the latest launcher version.

The file looks like:

```json
{
    "version": "4.0.1",
    "url": "http://example.com/versions/4.0.1.jar.pack"
}
```

The version should correspond to the version in `build.gradle` (in the source code). Change "4.0.1" to whatever version is in `build.gradle` at the moment.

You can also change the version to `build.gradle` to whatever you want. Unlike the package/modpack version, this version **must** be a proper version string (X.Y.Z), and you should always increase it. Note that 1.1.10 is greater than 1.1.9, and 1.2.0 is greater than both 1.1.9 and 1.1.10.

## Creating the .jar.pack

Take the launcher file and run it through the [pack200 tool](http://docs.oracle.com/javase/7/docs/technotes/tools/share/pack200.html) that comes with the JDK. Upload this to the website and also change the URL in latest.json (also on your site).

```
pack200 --no-gzip launcher.jar.pack launcher-X.Y.Z-all.jar
```

(That command makes `launcher.jar.pack` from `launcher-X.Y.Z-all.jar` in the same folder.)

## Customizing the Bootstrapper

Inside the folder `launcher-bootstrap/src/main/resources/com/skcraft/launcher/` will be:

* `lang/`, which contains language files you should change
* `bootstrap.properties`, which contain important settings you must change
* `bootstrapper_icon.png`, which is the bootstrapper icon

![Bootstrap Resources](http://i.imgur.com/ieVagfT.png)

The properties file is one of the most important. It looks like:

```properties
homeFolderWindows=Example Launcher
homeFolder=.examplelauncher
launcherClass=com.skcraft.launcher.Launcher
latestUrl=http://example.com/latest.json
```

* "homeFolderWindows" is the folder in "My Documents" (i.e. `C:\Users\Name\Documents\Example Launcher`)
* "homeFolder" is the folder in the user's home folder (i.e. `/home/.examplelauncher`)
* "launcherClass" does not need to be changed unless you are using the [[Fancy Launcher]]
* "latestUrl" should point to `latest.json` on your website

## Recompiling

1. Recompile the entire launcher again (using `gradlew clean build`).
2. Double click the `-all.jar` file in `launcher-bootstrap/build/libs` to make sure it works.
3. Check your home folder (BSD/Linux/Mac OS X users) or `My Documents` (Windows users) to see the folder name that you used.

![My Documents](http://i.imgur.com/aYLSbo2.png)

If everything works, you are done! Give players a copy of the bootstrapper `-all.jar` file.

## Distributing Executables

While you can release a .jar file and it will work for most users, it comes with two downfalls: (1) if the user doesn't have Java installed, then it will simply not work; and (2) you do not have an icon for your application.

There are two ways to solve the problem:

1. Wrap the .jar into an .exe for Windows and an .app for Mac OS X.
2. Make an installer program.

### Making an .exe

Use something like [launch4j](http://launch4j.sourceforge.net/), [WinRun4J](http://winrun4j.sourceforge.net/), [Excelsior JET](http://www.excelsiorjet.com/), or [JSmooth](http://jsmooth.sourceforge.net/) to wrap a .jar into an .exe.

Be aware that Internet Explorer and Google Chrome will consider an .exe untrustworthy unless it either has been (1) downloaded many, many times or (2) it has been [digitally signed](https://stackoverflow.com/questions/252226/signing-a-windows-exe-file) (however, you have to pay for a "code signing certificate").

If you don't plan to sign your .exe, know that the download count is specific to each version of the .exe, so if you release a new version, the download count will be reset. For that reason, you should be using the bootstrapper because it's an .exe that you will rarely need to update. With the bootstrapper, you can still deploy launcher updates as frequently as you want.

## Pushing Launcher Updates

Whenever you want to push an update:

1. Update the version in `build.gradle` (NOTE: Unlike the versions for modpacks, this version should actually be a proper version like #.#.# or #.#, or #).
2. Recompile the launcher.
3. Upload the pack-compressed version of your .jar.
4. Update the version number and URL in `latest.json`.

You never should need to update the bootstrapper.