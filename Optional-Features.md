You can make certain files optional that the user may opt into installing.

![Optional Features](http://i.imgur.com/bPwxIkU.png)

There are two ways to make files optional:

## info.json files

These files appear alongside the file to make optional. This approach is simpler than the other one but it is limited to single files (or at least files in the same folder with the same prefix).

In them, they contain:

```json
{
  "feature": {
    "name": "SomeMinimap",
    "description": "SomeMinimap gives you a cool minimap.",
    "recommendation": "starred",
    "selected": true
  }
}

```

* "name" is the name of the "feature"
* "description" is a short description that the user can read
* "recommendation" can be omitted, or it can be `starred` or `avoid` 
* "selected" can be `true` to have it selected by default or `false` to have it unselected by default 

If the .jar is named `CoolGrass-1.0.jar`, you can name the `.info.json` file one of many choices:

* `CoolGrass-1.0.jar.info.json`
* `CoolGrass-1.0.info.json`
* `CoolGrass-1.info.json`
* `CoolGrass.info.json`
* `CoolGra.info.json`
* `CoOlGRa.info.json`

As you see, you can simply use the prefix of the file that you want to make optional.

## modpack.json

In ``modpack.json``, features can be added there instead:

```json
{
  "name": "Example Package",
  "title": "Example Package (Beta)",
  "gameVersion": "1.7.2",
  "launch": {},
  "userFiles": {},
  "features": [
    {
      "properties": {
        "name": "Minimap",
        "description": "This is some map that shows on your HUD.",
        "recommendation": "starred",
        "selected": true
      },
      "files": {
        "include": [
          "mods/minimap*"
        ]
      }
    },
    {
      "properties": {
        "name": "Shaders",
        "description": "This may fry your computer.",
        "selected": true
      },
      "files": {
        "include": [
          "mods/shader*",
          "shaders/*",
        ]
      }
    }
  ]
}
```