**PC(Windows/Linux/Mac) instructions**
1. Download/Clone the project.
2. Download Godot 3.0.6 Here: https://downloads.tuxfamily.org/godotengine/3.0.6/
3. Get Pokemon Uranium in your own way.
4. Copy the folders 'Audio', 'Fonts', and 'Graphics' into the Project-Uranium-Godot project folder.
5. Open Godot -> Import -> Select the project.godot file.
6. Wait for assets to import. This will take a while.
7. Open Project-> Project Settings -> Application -> Run.
8. Make sure Main Scene is set to 'res://IntroScenes/Intro.tscn'
9. Scroll down to Display and select Window.
10. Make sure Resizable is set to On, Stretch Mode to 2d, and Aspect to keep.
11. You can test the current state of the project by pressing the play button in the top right corner of the editor.
12. Download and install the Export Template in Editor -> Manage Export Templates.
13. Build the project in Project -> Export.
14. Add the Preset for your platform if not there.
15. Select Export Project and save it to a location.

**Cool looking logo**

![](https://orig00.deviantart.net/41a0/f/2016/104/a/f/pou_by_fungumars-d9yxctl.ico)

You can get a cool looking logo for the game here: https://www.deviantart.com/fungumars/art/Pokemon-URANIUM-ICON-602858793

**Android instructions**

Download and Install Android SDK here: https://developer.android.com/studio/
Download and Install a Java JDK (Oracle Jave 8 JDK recommended here: https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

Once that is done, follow steps 1 to 7 above then continue here.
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