In order to have **IBM Notifier** be able to show Notification Center banners (temporary) and alerts (persistent) you need to set the correct notification settings for the two components bundle identifiers.

Bundle IDs:
- **Alert**: com.ibm.cio.notifier.alert
- **Banner**: com.ibm.cio.notifier.banner

The best way to do it is through a Configuration Profile (.mobileconfig).
![](https://github.com/IBM/mac-ibm-notifications/blob/main/Images/Alerts/alert_profile_settings.png)

The payload of this configuration profile must define an `AlertType` = 1 (Banners) for the Banner component and an `AlertType` = 2 (Alerts) for the Alert component.
![](https://github.com/IBM/mac-ibm-notifications/blob/main/Images/Alerts/alert_profile_xml.png)

In Jamf Pro the configured Notifications payloads should look like this
![](https://github.com/IBM/mac-ibm-notifications/blob/main/Images/Alerts/alert_profile_jps_4.png)

As you can see from the images this is how we have setup our own branded IBM Notifier. You can anyway use also two different configuration profiles, one for each component.

[Notifications MDM payload settings for Apple devices](https://support.apple.com/guide/mdm/notifications-payload-settings-mdm46b6547ba/web)


