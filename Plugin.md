## Commands
Every command begins with `/show`:
| Command | Permission | Description |
|:-------:|:----------:|:----------- |
| `/show` | `lightshow.show` | Displays information about the current song. |
| `/show reload` | `lightshow.reload` | Reloads the plugin. |
| `/show start` | `lightshow.start` | Starts Art-Net. |
| `/show stop` | `lightshow.stop` | Stop Art-Net. |
| `/show toggle` | `lightshow.toggle` | Toggles if a player can see the show. |
| `/show warning` | `lightshow.warning` | Displays photosensitivity warning. |

## Config
Yes, against the mainstream I'm not using the popular YAML format. I just prefer JSON. (Shouldn't be too hard to understand)

### Stage
`information` - Simple information message about the current song.\
`NoCurrentSong` - Simple information message that no song is playing.\
Both these messages work with fixture `SongSelector`.\
`Warning` - Photosensitivity warning.\
`Location` - Location of where the stage is, used to check nearby players for:\
`Radius` - Maximum distance a player can be from given location for him to see the show.

### Commands
`NoPermission` - No permission message.\
`NotAllowed` - Not allowed message.\
`Reload` - Reload message.\
`ToggleOn` - Toggled message see the show.\
`ToggleOff` - Toggle message to not see the show.\

### ArtNet
`Ip` - See [Art-Net](https://github.com/Exenco/Light-Show/wiki/Art-Net).\
`Port` - See [Art-Net](https://github.com/Exenco/Light-Show/wiki/Art-Net).\
`Starting` - Information message that Art-Net is starting.\
`AlreadyStarted` - Information message that Art-net has already started.\
`Stopping` - Information message that Art-Net is stopping.\
`AlreadyStopped` - Information message that Art-net has already stopped.

### DmxEntries
Here you enter what file in `plugins/Light-Show/DmxEntries` is what universe.\
For example:
```
{
  "Universe": 1,
  "Filename": Universe1,
  "Offset": 30
},
{
  "Universe": 2,
  "Filename": Fireworks
}
```
Corresponds to the file `Universe1.json` being universe 1 and file `Fireworks.json` being universe 2. Universe1 thowever has an offset of 30, meaning every dmxId is being positively offset by 30. (Not having offset entry corresponds to offset 0)

### EffectSettings
Just some global values for the fixtures to go by.\
`SongSelector.MaxValue` - Max amount of loadable songs. (easier for control)\
`Beacon.DisabledBlock` - Block for disabling a beacon.\
`MovingLight.XTexture` - Textures for X state.

## Sub-Configs

-> Again, some other time