## Commands
Every command begins with `/show`:\
`/show` - Displays information about the current song.\
`/show reload` - Reloads the plugin.\
`/show start` - Starts Art-Net.\
`/show stop` - Stop Art-Net.\
`/show tos` - Displays photosensitivity warning.

## Config
Yes, against the mainstream I'm not using the popular YAML format. I just prefer JSON. (Shouldn't be too hard to understand)

### Stage
`information` - Simple information message about the current song.\
`NoCurrentSong` - Simple information message that no song is playing.\
Both these messages work with fixture `SongSelector`.\
`TermsOfService` - Photosensitivity warning.\
`Location` - Location of where the stage is, used to check nearby players for:\
`Radius` - Maximum distance a player can be from given location for him to see the show.

### ArtNet
`Ip` - See [Art-Net](https://github.com/Exenco/Light-Show/wiki/Art-Net).\
`Port` - See [Art-Net](https://github.com/Exenco/Light-Show/wiki/Art-Net).\
`Starting` - Information message that Art-Net is starting.\
`AlreadyStarted` - Information message that Art-net has already started.\
`Stopping` - Information message that Art-Net is stopping.\
`AlreadyStopped` - Information message that Art-net has already stopped.

### DmxUniverses
Here you enter what file in `plugins/Light-Show/DmxUniverses` is what universe.\
For example:
```
{
  "Id": 1,
  "Filename": Universe1
},
{
  "Id": 2,
  "Filename": Fireworks
}
```
Corresponds to the file `Universe1.json` being universe 1 and file `Fireworks.json` being universe 2.

### Songs
Same principle as DmxUniverses.

### Logos
Same principle as DmxUniverses.

### Fireworks
Same principle as DmxUniverses.

### EffectSettings
Just some global values for the fixtures to go by.\
`SongSelector.MaxValue` - Max amount of loadable songs. (easier for control)\
`Beacon.DisabledBlock` - Block for disabling a beacon.\
`MovingLight.XTexture` - Textures for X state.

### Commands
`NoPermission` - No permission message.\
`NotAllowed` - Not allowed message.\
`Relaod` - Reload message.

## Sub-Configs

-> Some other time