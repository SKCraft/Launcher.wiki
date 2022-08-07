![Loaders](http://i.imgur.com/jmaINfZ.png)

Mod loaders like Forge, LiteLoader, Fabric, and a small minority of other mods make modifications to the version manifest. Changes include:

* Adding more libraries to the list
* Adding processors that run when the pack is installed
* Changing the main class
* Appending to or replacing the command line arguments

The builder currently supports several different types of loaders, and more may be added on request.
Below are some details on each loader type.

### Legacy (pre-1.13) Forge

Prior to 1.13, the only installer style in-use was the legacy Forge style. Files using this loader style include:

- Old Forge installers
- LiteLoader installers

### Modern (post-1.13) Forge

Since 1.13, Forge uses a new style of loader manifest. These loaders can include additional processing steps that run at the end of pack updates.

Currently the only loaders using this style are new Forge installers.

### Fabric

The Fabric loader processor is a special case, in that it's Fabric-specific.
To use it, you need to locate a Fabric Loader jar, which at time of writing is difficult to find.

The easiest way to get hold of a Loader jar is from the [Fabric Maven](https://maven.fabricmc.net/net/fabricmc/fabric-loader/).
Below you can see the latest available version; find that version's folder in the list, and then download `fabric-loader-VERSION.jar` (not the sources or javadoc jars!)

![Maven metadata URL](https://img.shields.io/maven-metadata/v?color=forestgreen&label=fabric-loader&metadataUrl=https%3A%2F%2Fmaven.fabricmc.net%2Fnet%2Ffabricmc%2Ffabric-loader%2Fmaven-metadata.xml)

**IMPORTANT: The Fabric Installer, which is more readily available, is version independent and cannot be used as a loader.**

### Quilt

Works basically the same as Fabric above. The [Quilt Maven](https://maven.quiltmc.org/repository/release/org/quiltmc/quilt-loader/) has loader JARs.

![Maven metadata URL](https://img.shields.io/maven-metadata/v?color=forestgreen&label=quilt-loader&metadataUrl=https%3A%2F%2Fmaven.quiltmc.org%2Frepository%2Frelease%2Forg%2Fquiltmc%2Fquilt-loader%2Fmaven-metadata.xml)