Mac@IBM Notifications provide also a "configuration mode" that lets you define some default values.

## Syntax
`~/Mac@IBM\ Notifications.app/Contents/MacOS/Mac@IBM\ Notifications [--config] [-reset] [-default_popup_bar_title] [-default_popup_icon_path] [-default_popup_timeout] [-default_banner_timeout] [-default_main_button_label]`

## Available configuration arguments
<details>
  <summary> -default_popup_bar_title </summary>

      Value: "text"

      Default pop-up's bar title. By default is set to "Mac@IBM Notifications".

      Example: -default_popup_bar_title "Title"

</details>

<details>
  <summary> -default_popup_icon_path </summary>

      Value: "text"

      Path for the default pop-up's icon.

      Example: -default_popup_icon_path "~/Icon/Path.png"

</details>

<details>
  <summary> -default_popup_timeout </summary>

      Value: integer

      Default pop-up's background timeout. By default is set to nil.

      Example: -default_popup_timeout 300

</details>

<details>
  <summary> -default_main_button_label </summary>

      Value: "text"

      Default main button label. By default is set to "Ok".

      Example: -default_main_button_label "Label"

</details>

## Set new values
To set new values for these parameters you must use the special argument `--config` followed by the [ argument value ] pairs.

**Usage:**
`~/Mac@IBM\ Notifications.app/Contents/MacOS/Mac@IBM\ Notifications --config -default_popup_bar_title "Test title" -default_popup_icon_path "~/Desktop/Icon.png" -default_popup_timeout 300 -default_main_button_label "Ok"`

## Reset original values
To reset one or more of these parameters to their original value you must use the argument `-reset` (in addition to `--config`) followed by the [ argument ] related to the parameters you desire to reset.

**Usage:**
`~/Mac@IBM\ Notifications.app/Contents/MacOS/Mac@IBM\ Notifications --config -reset -default_popup_bar_title -default_popup_icon_path -default_popup_timeout -default_main_button_label`
