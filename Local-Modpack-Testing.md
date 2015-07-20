If you've been able to compile the launcher, you can use the staging tool to easily test a modpack without having to upload files anywhere.

## Usage

Inside the `staging-tool/build/dist/` folder, you will find a `stagingtool` folder. Copy this folder to your modpack's folder (the one containing `src/` and so on).

To test your modpack, simply run `build_and_launch.bat`. The modpack builder tool will be invoked, a temporary local web server (on port 28888) to host the files will be started, and the launcher will be loaded. Upon closing the launcher, the local web server will be shutdown.

The test launcher will store its files into `stagingtool/launcher/`, while the generated modpack files will go into `www/`. The news page, the package listing, and the latest version file are generated when requested so you won't find them in the `www/` folder.

See the HOW_TO_USE.html file for more instructions.

## Uploading the Generated Files

Rather than going through the main tutorial on building the modpack ("Building the Modpack"), you could actually just upload the contents of the `www/` folder, though you still have to setup the package listing file.

However, the downside of using what the staging tool outputs is that you will not be able to control the version of the modpack. The staging tool uses the current date and time as the version.