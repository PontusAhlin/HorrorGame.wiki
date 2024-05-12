# Storage

## Storage.cs

The storage script is held by an empty ganeObject called StorageHolder. The gameObject itself is automatically generated when calling Storage.GetStorage() and uses the singleton pattern to persist in between scenes. By using a local JSON the data can easily be stored in between sessions and change in structure upon update of game content.

## Adding More Methods

_Note that there are to-do lists inside the script file. Read these before you start adding additional methods (search for "TOTO")._

If you want to add more methods to the file, make sure to adjust the StorageData class at the bottom of the file to fit the new desired JSON file structure correctly. The code will generate a new local JSON file if the structure does not match the current one upon the next run. Next, you add the desired getters, setters, and adders. Make sure to follow this pattern to keep the class concise.

### Examples
```
# Setting username
Storage.SetUsername("Banana");

# Music volume
Storage.SetMusicVolume(0.5f);
Storage.GetMusicVolume();

# Adding a highscore
Storage.AddToTopFiveHighscore(Storage.GetUsername() + ":" + score.ToString());
```