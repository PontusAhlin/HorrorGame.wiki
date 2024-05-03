# Storage

## Storage.cs

The storage is handled by the static class called Storage, containing static variables and methods. It does so by using getters, setters, and adders for different data and targets a local JSON file with a structure defined in the script file as this data must be stored permanently on the device. This removed most of the collision concerns, but collisions can still occur but are unlikely due to the unfrequent usage of the storage.

## Adding More Methods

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