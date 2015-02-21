The server modpack deployer tool copies files to the right places, but it is not smart as the client deployment code: it won't remove deleted files. You are advised to potentially delete the entire `mods/` folder on the server right before deployment, although make sure that that doesn't cause the removal of data.

To use the deployer tool, run:

```
java -cp launcher-builder-X.Y.Z-SNAPSHOT-all com.skcraft.launcher.builder.ServerCopyExport
  --source src
  --dest /path/to/server/dir/
```

The deployer will also not build the server for you (Forge server, etc.) as you may be using a custom server software anyway.