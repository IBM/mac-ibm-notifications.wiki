# Mac@IBM Notification Agent Help Page

## Usage: 
`~/Mac@IBM\ Notifications.app/Contents/MacOS/Mac@IBM\ Notifications [-type] [-bar_title] [-title] [-subtitle] [-icon_path] [-accessory_view_type] [-accessory_view_payload] [-main_button_label] [-main_button_cta_type] [-main_button_cta_payload] [-secondary_button_label] [-secondary_button_cta_type] [-secondary_button_cta_payload] [-tertiary_button_label] [-tertiary_button_cta_type] [-tertiary_button_cta_payload] [-help_button_cta_type] [-help_button_cta_payload] [-timeout] [-always_on_top] `

## Arguments details:
### -type (Mandatory): [ popup | banner ]
      The UI type of the notification.
      Example: -type popup
### -bar_title: 
      The bar title for the "popup" UI type. Not used for "banner" UI type.
      Example: -bar_title "Bar Title"
### -title: 
      The title of the notification.
      Example: -title "Title"
### -subtitle: 
      The subtitle of the notification.
      Example: -subtitle "Subtitle"
### -icon_path: 
      The custom icon path defined for this notification (Available only for popup "type")
      Example: -icon_path "~/Icon/Path.png"
### -accessory_view_type: [ text | whitebox | timer | image | video | progressbar | input | securedInput ]
      The UI type for the needed accessory view.
      Example: -accessory_view_type text
### -accessory_view_payload: 
      The payload for the accessory view:
      - Text for [ text | whitebox ] view type;
      - Seconds for [ timer ] view type;
      - File path/link for [ image | video ] view type;
      - Text with the format "/percent DOUBLE /top_message TEXT /bottom_message TEXT /user_interaction_enabled BOOL /user_interruption_allowed BOOL" for [ progressbar ] view type;
      - Text as placeholder for the [ input | securedInput ] view type.
      Example: -accessory_view_payload "Something"
### -main_button_label: 
      The label of the main button
      Example: -main_button_label "Main button title"
### -main_button_cta_type: [ none | link ]
      The call to action type for the main button (default: none -> exit).
      Example: -main_button_cta_type link
### -main_button_cta_payload: 
      An URL if [ link ] cta type defined.
      Example: -main_button_cta_payload "URL"
### -secondary_button_label: 
      The label of the secondary button.
      Example: -secondary_button_label "Secondary button title"
### -secondary_button_cta_type: [ none | link ]
      The call to action type for the secondary button (default: none -> exit).
      Example: -secondary_button_cta_type link
### -secondary_button_cta_payload: 
      An URL if [ link ] cta type defined.
      Example: -secondary_button_cta_payload "URL"
### -tertiary_button_label: 
      The label of the tertiary button.
      Example: -tertiary_button_label "Tertiary button title"
### -tertiary_button_cta_type: [ link | exitlink ]
      The call to action type for the tertiary button.
      Example: -tertiary_button_cta_type link
### -tertiary_button_cta_payload: 
      A mandatory URL if [ link ] cta type defined, optional if [ exitlink ] cta defined.
      Example: -tertiary_button_cta_payload "URL"
### -help_button_cta_type: [ link | infopopup ]
      The call to action type for the help button.
      Example: -help_button_cta_type link
### -help_button_cta_payload: 
      An URL for [ link ] cta type or text for [ infopopup ] cta type.
      Example: -help_button_cta_payload "URL"
### -timeout: 
      The timeout for the notification. After this amount of seconds the main action is triggered if no [ timer ] accessory view was defined. Available only for [ popup ] UI type.
      Example: -timeout 300
### -always_on_top: 
      Flag that tells the UI to keep the popup always on top of the window hierarchy.
      Example: -always_on_top

## Special arguments:
### --help 
      Show help's page
### --version
      Show app's version
### --v
      Verbose mode

## Configuration arguments:
### -default_popup_bar_title:
      Default popups bar title.
      Example: -default_popup_bar_title "Title"
### -default_popup_icon_path:
      Path for the default popups icon.
      Example: -default_popup_icon_path "~/Icon/Path.png"
### -default_popup_timeout:
      Default popups background timeout.
      Example: -default_popup_timeout 300
### -default_banner_timeout:
      Default banners backgound timeout.
      Example: -default_banner_timeout 300
### -default_main_button_label:
      Default main button label.
      Example: -default_main_button_label "Label"
### -reset
      Reset all the values defined by the arguments that follow this.
### Example 
      Set
      ~/Mac@IBM\ Notifications.app/Contents/MacOS/Mac@IBM\ Notifications --config -default_popup_bar_title "Test title" -default_popup_icon_path "~/Desktop/Icon.png" -default_popup_timeout 300 -default_banner_timeout 300 -default_main_button_label "Ok" 

      Reset
      ~/Mac@IBM\ Notifications.app/Contents/MacOS/Mac@IBM\ Notifications --config -reset -default_popup_bar_title -default_popup_icon_path -default_popup_timeout -default_banner_timeout -default_main_button_label 

## Return values:
* 0 - Main button clicked.
* 1 - Internal error.
* 2 - Secondary button clicked.
* 3 - Tertiary button clicked.
* 200 - Untracked success.
* 201 - User dimissed the notification banner
* 239 - Received SigInt.
* 250 - Invalid number of arguments.
* 255 - Invalid arguments syntax.
* 260 - Unable to load resources

## Syntactic rules:
* At least one argument between [ -title | -subtitle | -accessory_view_type + -accessory_view_payload ] must be defined to present a popup/banner.
* By default tertiary button on [ popup ] UI type is not destructive. Use [ exitlink ] cta type to trigger a link (optional) and make it destructive for the popup.
* In general if a call to action type is defined for a button, must be defined also the related payload. Except for the cta types [ none | exitlink ].

## Be aware of:
* If no call to action type defined for a button the default one is [ none ], that simply return the exit code related to the clicked button.
* Help button will not be showed on [ banner ] UI type.
* Accessory views will not be showed on [ banner ] UI type.

## Usage examples:
* **Popup UI:** `~/Mac@IBM\ Notifications.app/Contents/MacOS/Mac@IBM\ Notifications -type popup -title "Test title" -subtitle "Test subtitle" -accessory_view_type whitebox -accessory_view_payload "Test accessory view" -main_button_label "Main button" -secondary_button_label "Secondary button" -tertiary_button_label "Tertiary button" -tertiary_button_cta_type link -tertiary_button_cta_payload "https://www.ibm.com" -help_button_cta_type infopopup -help_button_cta_payload "Test help text"`
* **Banner UI:** `~/Mac@IBM\ Notifications.app/Contents/MacOS/Mac@IBM\ Notifications -type banner -title "Test title" -subtitle "Test subtitle" -accessory_view_type whitebox -accessory_view_payload "Test accessory view" -main_button_label "Main button" -secondary_button_label "Secondary button" -tertiary_button_label "Tertiary button" -tertiary_button_cta_type link -tertiary_button_cta_payload "https://www.ibm.com"`
