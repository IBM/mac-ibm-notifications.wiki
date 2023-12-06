In order to distribute the app you need to:
* Change the app bundle identifier;
* Archive it;
* Sign it;
* Send it to the Apple notarization service;
* Staple notarization ticket to the app;
* Export it for distribution.

The process has been made really easy and fast from Apple using Xcode.  
Let's see in detail how it looks like.

## What you need?
* **Apple ID** enrolled in your company's **Apple Developer Enterprise Program**;
* Latest **Xcode** (available on the [App Store](https://apps.apple.com/sk/app/xcode/id497799835?mt=12));
* Your team **Developer ID Application** certificate installed in you Keychain.  

## The steps
1. The first mandatory task is to change the bundle app bundle Identifier for each target. A bundle ID or bundle identifier uniquely identifies an application in Apple's ecosystem. This means that no two applications can have the same bundle identifier. This also means that your custom version of the **IBM Notifier** (Mac@IBM Notifications) app needs a new bundle ID. The bundle ID formats that we suggest are: 
   * `com.<your-comany-name>.<optional-business-unit>.notifier` for the core component
   * `com.<your-comany-name>.<optional-business-unit>.notifier.alert` for the alert component
   * `com.<your-comany-name>.<optional-business-unit>.notifier.banner` for the banner component
   * `com.<your-comany-name>.<optional-business-unit>.notifier.popup` for the pop-up component
   * `com.<your-comany-name>.<optional-business-unit>.notifier.onboarding` for the onboarding component
![](https://github.com/IBM/mac-ibm-notifications/blob/main/Images/Sign%26Notarize/0.png)
1. Once you're ready to distribute the app the first thing to do is to Archive it: go on "**Product**" -> "**Archive**"
![](https://github.com/IBM/mac-ibm-notifications/blob/main/Images/Sign%26Notarize/1.png)
1. It will take a while but at the end you'll se the **Organiser** window with the archives list for your app. Select the latest one and then hit "**Distribute App**"
![](https://github.com/IBM/mac-ibm-notifications/blob/main/Images/Sign%26Notarize/2.png)
1. Chose **Custom**
![](https://github.com/IBM/mac-ibm-notifications/blob/main/Images/Sign%26Notarize/3.png)
1. Chose **Developer ID**
![](https://github.com/IBM/mac-ibm-notifications/blob/main/Images/Sign%26Notarize/4.png)
1. Chose **Upload**
![](https://github.com/IBM/mac-ibm-notifications/blob/main/Images/Sign%26Notarize/5.png)
1. If you added some capabilities that requires a custom provisioning profile please select it and then hit "**Next**"
![](https://github.com/IBM/mac-ibm-notifications/blob/main/Images/Sign%26Notarize/6.png)
1. Hit "**Upload**" and wait until it finish
![](https://github.com/IBM/mac-ibm-notifications/blob/main/Images/Sign%26Notarize/7.png)
1. At the end of the upload you'll see something like this if everything went well:
![](https://github.com/IBM/mac-ibm-notifications/blob/main/Images/Sign%26Notarize/8.png)
1. Now it's time to wait until the Apple notarisation service doesn't do all the needed checks. At the end of this process the archive in the organiser should present the "**Ready to distribute**" status
![](https://github.com/IBM/mac-ibm-notifications/blob/main/Images/Sign%26Notarize/9.png)
1. Last hit "**Export Notarized App**" to save the signed and notarised app locally. It is now ready to be distributed!
![](https://github.com/IBM/mac-ibm-notifications/blob/main/Images/Sign%26Notarize/10.png)

## Apple documentation about Sign and Notarization of macOS App
* [Notarizing macOS Software Before Distribution](https://developer.apple.com/documentation/xcode/notarizing_macos_software_before_distribution)
* [Resolving common notarization issues](https://developer.apple.com/documentation/xcode/notarizing_macos_software_before_distribution/resolving_common_notarization_issues)
* [Create, export, and delete signing certificates](https://help.apple.com/xcode/mac/current/#/dev154b28f09)
* [Upload a macOS app to be notarized](https://help.apple.com/xcode/mac/current/#/dev88332a81e)