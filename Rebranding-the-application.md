### Changing the application name and bundle identifier
![change_app_name](https://github.com/IBM/mac-ibm-notifications/blob/main/Images/rebranding/change_app_name_and_budle_id.png)
1. To change application name open the project in Xcode, in Project Navigator select "Notification Agent" and double click on target "Mac@IBM Notifications" (nr. 1 on picture above).  
2. Then change bundle identifier (nr. 2 on picture above) - see detailed description [here](https://github.com/IBM/mac-ibm-notifications/wiki/Archive,-sign-and-notarize-the-app#the-steps)

### Changing pop up bar title
![change_pop_up_title](https://github.com/IBM/mac-ibm-notifications/blob/main/Images/rebranding/change_pop_up_title.png)
1. To change a default pop up bar title open file `Localizable.strings` located in `Notification Agent -> Resources`
2. Change the value on line 11 to anything suitable to your needs (marked with red arrow on the screenshot above)
3. Press `CMD+s` to save the changes

### Changing application icons
There are two kinds of icons in this application. App icons - used as an application icons by macOS and icon on a banner notification, and `default_icon` used as an icon on a pop ups.  
To change them, in Project Navigator select and right click folder `Resources -> Assets.xcassets`. Choose option `Show in Finder` as per screenshot below  


![open_assets_in_finder](https://github.com/IBM/mac-ibm-notifications/blob/main/Images/rebranding/open_assets_in_finder.png)

Inside Finder you will see all the icons used by the app.

![icons_in_finder](https://github.com/IBM/mac-ibm-notifications/blob/main/Images/rebranding/upload_icons.png)

1. To change app icon, replace all `PNG` files inside `AppIcon.appiconset` folder, with your custom icon files. The file names and resolution **must be exactly same** as the original files. For example file `16x16@2x.png` must be named `16x16@2x.png` and must have resolution 32x32 pixels.
2. To change a pop up icon, replace file `512x512@2x.pdf` inside `Common -> default_icon.imageset` folder with your custom icon file. The file name **must be the same** as the original file, and for best result we recommend keeping the resolution at 1024x1024 pixels 