Achievements are stored in two locations: first in their own unique classes (containing title, description, and unique logic), as well as in the Storage class keeping track of what achievements have been reached. The developer does however not need to interact directly with the Storage class as this goes via the Achievement's own class.

## Achievement Classes

Each achievement uses the achievement interface declared in AchievementInterface.cs which holds a set of variables and methods. It sets a foundation for how each achievement class should be constructed, but leaves room for more complex progress (session-based).

An achievement has the following main variables:

```
private int     index;          // Index of the achievement (must be unique).
private string  title;          // Title of the achievement.
private string  description;    // Description of the achievement.
private bool    isAchieved;     // If the achievement is archived or not.
private int     progress;       // Progress of the achievement.
private int     maxProgress;    // Maximum progress of the achievement (progress = maxProgress -> archived).
private Sprite  icon;           // Icon of the achievement.
```

"progress" and "maxProgress" are used to add support for non-binary achievements.

Where index 

## Storage Class

The storage class has three methods made for achievements. All these functions are seen in the example snippet below:

```
# Example
Storage.SetAchievementProgress(0, 8);
Storage.SetAchievementArchieved(0, true);
Storage.GetAchievement(0);
```

The method Storage.SetAchievementProgress/2 is used for keeping track of the progress of more complex achievements. Such as "Survive 10 times".