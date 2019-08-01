**PC(Windows/Linux/Mac) instructions**
1. Download/Clone the project.
2. Download Godot 3.1.1 Here: https://downloads.tuxfamily.org/godotengine/3.1.1/
3. Get Pokemon Uranium in your own way.
4. Copy the folders 'Audio', 'Fonts', and 'Graphics' into the Project-Uranium-Godot project folder.
5. Follow instructions in ‘Fixing Assets’ bellow.
6. Open Godot -> Import -> Select the project.godot file.
7. Wait for assets to import. This will take a while.
8. Open Project-> Project Settings -> Application -> Run.
9. Make sure Main Scene is set to 'res://IntroScenes/Intro.tscn'
10. Scroll down to Display and select Window.
11. Make sure Resizable is set to On, Stretch Mode to 2d, and Aspect to keep.
12. You can test the current state of the project by pressing the play button in the top right corner of the editor.
13. Download and install the Export Template in Editor -> Manage Export Templates.
14. Build the project in Project -> Export.
15. Add the Preset for your platform if not there.
16. Select Export Project and save it to a location.

**Fixing Assets**

Due to the upgrade to a newer version of Godot, it made me aware of some broken asset files in Pokemon Uranium that need to be fixed before using them. I recommend to use a program called FFmpeg (which is free and opensource) to preform these fixes as it would be simple for you to copy and paste commands into the terminal which minimizes errors. If you are confident in your skills in a photo editing software and in an audio editing software you can use them instead.

You can get FFmpeg here: https://ffmpeg.org/download.html

1. Go to the ‘Graphics’ folder and open the ‘Transitions’ folder.
2. Delete ‘RotatingPieces.png’
3. Go to the ‘Graphics’ folder and open the ‘Pictures’ folder.
4. Delete ‘dialup.png’
5. Go to the ‘Audio’ folder and open the ‘SE’ folder.
6. We need to decompress the ‘computerclose.WAV’ and the ‘computeropen.WAV’ files. (Yes I know that wave files are suppose to be uncompressed raw audio but they actually can be compressed.)
To do this in ffmpeg first create a new folder somewhere else in your computer. We will use this folder to hold some files that we will move round. You can name it whatever you like but I will refer to it as the ‘ffmpeg’ folder. When we are finished fixing the assets you can delete this folder and everything in it. Copy the ffmpeg executable into this folder.

7. Copy ‘computerclose.WAV’ and the ‘computeropen.WAV’ into the ‘ffmpeg’ folder.

8. Open your computer’s command line interface. This is called the command prompt in windows and the terminal in Mac and Linux (For Linux users, if you have ffmpeg installed thorough your package manager disregard the ‘./’ in the beginning of the command). Type ‘cd [ffmpeg folder path]’ to change the working directory. An example is ‘cd C:\\users\username\folders\ffmpeg’

9. Type this in the command line interface 
For Windows:  `ffmpeg.exe -i “computerclose.WAV” -c:a pcm_s16le “computerclosePCM.wav”`
and again for the other file: `ffmpeg.exe -i “computeropen.WAV” -c:a pcm_s16le “computeropenPCM.wav”`

For Mac and Linux: `./ffmpeg -i “computerclose.WAV” -c:a pcm_s16le “computerclosePCM.wav”`
and again for the other file: `./ffmpeg -i “computeropen.WAV” -c:a pcm_s16le “computeropenPCM.wav”`

10. Copy the new ‘computeropenPCM.wav’ and ‘computerclosePCM.wav’ files into the ‘SE’ folder in the ‘Audio’ folder.

11. Delete the original ‘computerclose.WAV’ and ‘computeropen.WAV’ files in the ‘SE’ folder in the ‘Audio’ folder.

12. Now we need to fix the ‘PU-Grasswalk.ogg’ file by remuxing it. It is the same as loading it in your audio editing software and exporting it. The original has broken headers.
For ffmpeg instructions: Copy ‘PU-Grasswalk.ogg’ file from the ‘SE’ folder in the ‘Audio’ folder (Same place in step 5) to the 'ffmpeg' folder.

13. Type this in the command line interface 
For Windows:  `ffmpeg.exe -i “PU-Grasswalk.ogg” -c:a copy “PU-GrasswalkFixed.ogg”`

For Mac and Linux: `./ffmpeg -i “PU-Grasswalk.ogg” -c:a copy “PU-GrasswalkFixed.ogg”`

14. Copy the new ‘PU-GrasswalkFixed.ogg’ file back into the ‘SE’ folder.

15. Delete the original ‘PU-Grasswalk.ogg’ file in the ‘SE’ folder

16. Lastly we need to crop and join the ‘Outside(new).png’ file to change the resolution to something Godot can use. This process is not scaling the image but rather cutting it into 2 pieces and join them together side by side into a single file. If you are doing this without ffmpeg in your photo editing software make sure the final ‘OutsideFixed.png’ has a resolution of 512x10569 with the top half on the left side and the bottom half on the right side. You will also need to remove 159 pixels from the bottom of the final image.
For ffmpeg instructions: Copy ‘Outside(new).png’ located inside the ‘Tilesets’ folder which is located inside the ‘Graphics’ folder. Copy it to the ‘ffmpeg' folder.

17. Type these commands into the command line interface:
For windows:

`ffmpeg.exe -i "Outside(new).png" -vf "crop=256:10528:0:0,pad=256:10728:0:0:0x000000@0x00" "OutsideTop.png"`

`ffmpeg.exe -i "Outside(new).png" -vf "crop=256:10728:0:10528" "OutsideBottom.png"`

`ffmpeg.exe -i "OutsideTop.png" -i "OutsideBottom.png" -filter_complex hstack,crop=512:10569:0:0 "OutsideFixed.png"`

For Mac and Linux:

`./ffmpeg -i "Outside(new).png" -vf "crop=256:10528:0:0,pad=256:10728:0:0:0x000000@0x00" "OutsideTop.png"`

`./ffmpeg -i "Outside(new).png" -vf "crop=256:10728:0:10528" "OutsideBottom.png"`

`./ffmpeg -i "OutsideTop.png" -i "OutsideBottom.png" -filter_complex hstack,crop=512:10569:0:0 "OutsideFixed.png"`

18. Copy the ‘OutsideFixed.png’ file into the ‘Tilesets’ folder.

19. Delete the ‘Outside(new).png’ file.

20. Congratulations you made it. I hope you learn something new about using your computer. :)
(BTW ffmpeg can be used to compress video files faster than handbreak)

**Cool looking logo**

![](https://orig00.deviantart.net/41a0/f/2016/104/a/f/pou_by_fungumars-d9yxctl.ico)

You can get a cool looking logo for the game here: https://www.deviantart.com/fungumars/art/Pokemon-URANIUM-ICON-602858793

**Android instructions**

Download and Install Android SDK here: https://developer.android.com/studio/
Download and Install a Java JDK (Oracle Jave 8 JDK recommended here: https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

Once that is done, follow steps 1 to 8 above in the PC instructions then continue here.
1. Make sure Main Scene is set to 'res://Utilities/MobileControls.tscn'.
2. Scroll down to Display and select Window.
3. Make sure Resizable is set to Off, Stretch Mode to disabled, and Aspect to ignore.
4. Open Editor -> Editor Settings
5. Scroll down to Export and select Android
6. Set the locations for Adb ('Location in Android SDK'/platform-tools/adb), Jarsigner ('Located in JDK folder'/bin/jarsigner), and the Debug Keystore(Provided in the project)
7. Follow steps 12 to 15 above.

Additional Information on how to build for Android here : http://docs.godotengine.org/en/3.0/getting_started/workflow/export/exporting_for_android.html

**What about iOS?**
While I have coded in support for iOS (at least in the Godot Engine side), building for iOS is possible but is even more complicated due to the lack of a .apk file counterpart on Apple devices. 

Check here for more infomation: http://docs.godotengine.org/en/3.0/getting_started/workflow/export/exporting_for_ios.html
You will be on your own at this point. Good Luck!