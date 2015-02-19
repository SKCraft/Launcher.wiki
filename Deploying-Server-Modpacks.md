The server modpack deployer tool copies files to the right places, but it currently does not remove existing files.

To use the deployer tool, run:

```
java -cp launcher-builder-X.Y.Z-SNAPSHOT-all com.skcraft.launcher.builder.ServerCopyExport \
  --source src \
  --dest /path/to/server/dir/```
