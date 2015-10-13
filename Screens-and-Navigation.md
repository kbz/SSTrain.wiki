#[Main Menu](http://i2.minus.com/iLNPh80TN7xPN.png)

This is the first screen you land in after the resources have loaded.

* Play/プレイ - This will take you to the song selection screen.
* Settings/設定 - This will take you to the settings screen.

#[Settings](http://i4.minus.com/i3noZbAPU0gZo.png)

In this screen, you can set various attributes from the game.

## Volume Settings:
* Song Volume
* Touch Feedback Volume
* Hint Sounds

## Timing Settings
* Global Offset (-1000 to +1000 ms)
* Input offset (-250 to +250 ms)
* Sync Mode (detailed below)

### Sync Mode
* Default - The one the application currently uses, shouldn't be changed unless you experience performance issues
* Constant Sync - sync will be constantly updated based on the current position of the song.
* Initial Sync - the game will attempt to sync in the first 500 ms of a song or 500 ms after the song was unpaused.
* Disabled - There will be no sync at all.

## Other
* Path to beatmaps **This is fixed** (note below*)
* Sorting Mode - specifies which sorting mode will be used for the songs in the song selection screen (tap to change)
* Reload Beatmaps 

Pressing the back button will cancel your changes and take you back  to the main menu. Tapping 'Save and Return' button will save/apply your settings and take you back to the Main Menu screen.

It is possible to save your beatmap files and have them located in a different folder if you create a link between sstrain and the location of your folder. Keep in mind that the folder structure must be the same. [reference](https://www.reddit.com/r/SchoolIdolFestival/comments/3nc85e/guide_lack_of_storage_space_to_play_llsif/)

#[Play/プレイ](http://i1.minus.com/iZBXf7aL5nJ9Z.png)

In this screen you can select the song you wish to play.
Buttons:

* Next - This will take you into the actual game screen
* Back - This will take you back into the Main Menu (selected song is preserved)

#[Song Screen](http://i4.minus.com/igmJafxXbEYi0.png)

This is the main part of the game. It consists of 4 elements:

* The tap zones (5)
* The combo/accuracy popups
* The accuracy bar (based on osu!'s) used to keep track of your accuracy overall
* The Notes. (they spawn from one of the 5 source spots on the top and then head towards the tap zones)

As soon as you enter this screen, you'll be greeted by a 'Tap to begin!' message.

You can pause the game at any time by pressing the back button.

To un-pause, simply tap the screen again.

#[Results Screen/結果発表](http://i1.minus.com/ib1ZWxcPkUNSfJ.png)

The results screen will display accuracy related information, as well as your 'combo' and the amount of each type of hits you had. Press the continue button to go back to the song selection screen, or press retry to try playing the song once again.

* Largest Combo: displays the largest combo achieved and if you've managed to get a Full Combo, the app will mention it!

* % Accuracy: Normalized accuracy calculation which uses the values below.
* Avg. Accuracy: The average accuracy for hits within 50% of the note speed (the BAD- range)
* Accuracy Range: The average of the notes under the average for the min, the average of the notes above the average for the max
* Unstable Rating: based on osu!'s formula, it is the standard deviation of all the hits multiplied by 10 - the lower, the better.

* Perfect-Great-Nice-Bad-Miss: Counters on each of the types of hits performed throughout the song.

Accuracy | % value 
---------|----------
Perfect| 100
Great | 75
Good | 50
Bad | 25
Miss | 0