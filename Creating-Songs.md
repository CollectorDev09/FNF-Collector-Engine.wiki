# Creating songs
At the moment, there's no chart editor to make songs, but if you're familiar with V-Slice charting, you can transfer charts pretty easily! Although it's a manual process there's a few things you'll need to change for the metadata file, and as of right now, bpm changes and events aren't supported yet (remember this engine is still early in development!).

## Adding the Song's Metadata
In your mod folder, you'll want to create a folder named data, and inside that folder, you'll wanna create a folder called songs, this is where all your charts will be. Go over to V-Slice, grab the data folder for the song you want to add in, and paste it in the songs folder for your mod. Open the metadata file, and inside "playData", add a parameter called "bpm". You'll want this value to the same bpm as the song, and remove the brackets around the value for the "opponentVocals" and "playerVocals" parameters. Here's an example of what a song's metadata should look like:

```
{
  "version": "2.2.4",
  "songName": "Bopeebo",
  "artist": "Kawai Sprite",
  "charter": "ninjamuffin99 + MtH",
  "offsets": {},
  "playData": {
    "songVariations": ["erect", "pico"],
    "difficulties": ["easy", "normal", "hard"],
    "bpm": 100.0,
    "strumlines": 2,
    "characters": {
      "player": "bf",
      "girlfriend": "gf",
      "opponent": "dad",
      "altInstrumentals": ["pico"],
      "opponentVocals": "dad",
      "playerVocals": "bf"
    },
    "stage": "mainStage",
    "noteStyle": "funkin",
    "ratings": { "easy": 1, "normal": 1, "hard": 2 },
    "album": "volume1"
  },
  "generatedBy": "Friday Night Funkin' - v0.8.1",
  "timeChanges": [{ "t": 0, "b": 0, "bpm": 100, "bt": [4, 4, 4, 4] }]
}
```