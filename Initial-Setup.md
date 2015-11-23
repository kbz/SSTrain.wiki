When you first install the app, it won't have any beatmap files, or music files loaded.

When you first open the app, you should check in [Settings/Other](http://i2.minus.com/ibzHABrexTjKax.png) screen where it is expecting you to have the files:

* Path to beatmaps: `/storage/emulated/0/sstrain`

If the folder doesn't exist, it will be created. (note that this folder won't be deleted on uninstall). Verify the folder was created by browsing your device's file system using a file manager (browse from your device rather than from a PC)

Folder Structure:

    /sstrain
    /sstrain/beatmaps
    /sstrain/soundfiles

In the `beatmaps` folder, you should place the .json files.
In the `soundfiles` folder you should place your song/music file (supported formats are MP3, OGG and WAV - however, the use of MP3 music files is strongly encouraged)

Either restart the application or go into `Settings > Other > Reload Beatmaps!`

You should now see the songs. If you do, then you're set up and ready to tap!