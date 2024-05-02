# Storage

## Storage.cs
The storage is handled by a file called Storage.cs containing static variables and methods. It does so by using getters and setters for different data and targets a local JSON file with a structure defined in the script file. This removed most of the collision concerns, but collisions can still occur but in unlikely due to the unfrequent usage of the storage.

### Examples
```
# Setting username
Storage.SetUsername("Banana");

# Adding a highscore
Storage.AddToTopFiveHighscore(Storage.GetUsername() + ":" + score.ToString())
```