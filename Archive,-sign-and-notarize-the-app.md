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
