The fancy launcher can be found in `launcher-fancy`. It is identical to the regular launcher except that it uses a skin.

![The Skin](https://github.com/SKCraft/Launcher/raw/master/readme/launcher_skinned.png)

The skin is currently defined in [FancyLauncher.java](https://github.com/SKCraft/Launcher/blob/master/launcher-fancy/src/main/java/com/skcraft/launcher/FancyLauncher.java) and it corresponds to one of the skins available from the [Substance library](https://insubstantial.github.io/insubstantial/substance/docs/skins/overview.html).

It uses Java's own skinning system, which is frankly a pain to use, but Substance provides a base skin to work from.

Substance adds about 2 megabytes to the file size of the launcher.