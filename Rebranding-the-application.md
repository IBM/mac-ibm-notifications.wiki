### Changing the application name and bundle identifier
![change_app_name](https://github.com/IBM/mac-ibm-notifications/blob/main/Images/rebranding/change_app_name_and_budle_id.png)
1. To change application name open the project in Xcode, in Project Navigator select "Notification Agent" and double click on target "Mac@IBM Notifications" (nr. 1 on picture above).  
2. Then change bundle identifier (nr. 2 on picture above) - see detailed description [here](https://github.com/IBM/mac-ibm-notifications/wiki/Archive,-sign-and-notarize-the-app#the-steps)

### Changing pop up title
![change_pop_up_title](https://github.com/IBM/mac-ibm-notifications/blob/main/Images/rebranding/change_pop_up_title.png)
1. To change a default pop up title open file `Localizable.strings` located in `Notification Agent -> Resources`
2. Change the value on line 11 to anything suitable to your needs (marked with red arrow on the screenshot above)
3. Press `CMD+s` to save the changes

### Changing application icons
There are two kinds of icons in this application. App icons - used as an application icons by macOS and icon on a banner notification, and `default_icon` used as an icon on a pop ups.  
To change them, in Project Navigator select and right click folder `Resources -> Assets.xcassets`. Choose option `Show in Finder` as per screenshot below  


![open_assets_in_finder](https://github.com/IBM/mac-ibm-notifications/blob/main/Images/rebranding/open_assets_in_finder.png)