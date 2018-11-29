**1)** To import the library(to downlaod) to your project, add the following lines to the project's `build.gradle` file. The last stable version is `2.5.5`

```gradle
repositories {
    maven { url 'https://dl.bintray.com/hummatli/maven/' }
}

dependencies {
    //This the libary of app-cross-promoter 
    implementation 'com.mobapphome.library:app-cross-promoter:2.5.5'

    //These dependencies have been used in this lib so you need to include them acording to gradle 3.0 and upper
    implementation 'org.jsoup:jsoup:1.10.2'
    implementation 'com.google.code.gson:gson:2.8.2'
    implementation 'com.github.bumptech.glide:glide:3.7.0'
    implementation 'com.android.support:recyclerview-v7:28.0.0'
}
```

**2)** Declare your global variable on the MainActivity of your project
> Kotlin:
```kotlin
var acpController: ACPController? = null
```
> Java:
```java
ACPController acpController = null;
```
**3)** Create an instance and call init() in the method of `onCreate()` of the MainActivity. Change the url to the root path of your services. The method of init()` has different variations with different arguments.  
> Kotlin: 
```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    acpController = ACPController.instance
    acpController!!.init(this, savedInstanceState, "https://project-943403214286171762.firebaseapp.com/mah_ads_dir/",
                "github_apps_prg_version.json", "github_apps_prg_list.json")
}
```
> Java: 
```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    acpController = ACPController.getInstance();
    acpController.init(this, savedInstanceState, "https://project-943403214286171762.firebaseapp.com/mah_ads_dir/",
        "github_apps_prg_version.json", "github_apps_prg_list.json")
}
```

**4)** Call the method of `onSaveInstanceState(outState)` to prevent to request the web service again and again when your activity recreates 
> Kotlin: 
```kotlin
override fun onSaveInstanceState(outState: Bundle?) {
    super.onSaveInstanceState(outState)
    acpController!!.onSaveInstanceState(outState!!)
}
```
> Java: 
```java
@Override
protected void onSaveInstanceState(Bundle outState) {
    super.onSaveInstanceState(outState);
    acpController.onSaveInstanceState(outState);
}
```

**5)** Call the method of `callExitDialog()` when your app quits. It opens the `ACPDlgExit` dialog. The method of `callExitDialog()` has three variations with different arguments.  By the help of this arguments, you can customize the `Info button` on the upper right corner of `ACPDlgExit` dialog.
> Kotlin:
```kotlin
override fun onBackPressed() {
    acpController!!.callExitDialog(this)
}
```
> Java:
```java
public void onBackPressed() {
    acpController.callExitDialog(activity);
}
```
**Note:** Your main activity has to implement `ACPDlgExit.ACPDlgExitListener` which has following methods (`onYes()`, `onNo()`, `onExitWithoutExitDlg()` , `onEventHappened(String eventStr)`) that are needed to be overridden, or it will through the `ClassCastExeption`. `"Your activity must implement ACPExitListener"` 
> Kotlin:
```kotlin
class MainActivity : AppCompatActivity(), ACPDlgExit.ACPDlgExitListener {
    override fun onYes() {}

    override fun onNo() {}

    override fun onExitWithoutExitDlg() {}

    override fun onEventHappened(eventStr: String) {}
}
```
> Java:
```java
public class MainActivity extends AppCompatActivity implements ACPDlgExit.ACPDlgExitListener{
    @Override
    public void onYes() {}

    @Override
    public void onNo() {}
    
    @Override
    public void onExitWithoutExitDlg() {}

    @Override
    public void onEventHappened(String eventStr) {}
}
```

**6)** To open `ACPDlgPrograms` call `callProgramsDialog()`. In library sample it has added to menu. `callProgramsDialog()` method has three variation with different arguments.  By the help oh this arguments you can customize `Info button` on the upper right corner of dilog. 
> Kotlin:
```kotlin
    ACPController.callProgramsDialog(activity)
```
> Java:
```java
    acpController.callProgramsDialog(activity);
```

**7)** To customize `AppCrossPromoter` dialog UI and overide colors set these values on your main projects `color.xml` file
```xml
<color name="acp_window_background_color">#FFFFFFFF</color>
<color name="acp_title_bar_color">#FF3F51B5</color>
<color name="acp_title_bar_text_color">#ffffff</color> 
<color name="acp_colorAccent">#FFFF4081</color>

<color name="acp_all_and_btn_text_color">#FF3F51B5</color>
<color name="acp_no_image_color">#3F51B5</color>
<color name="acp_program_item_desc_text_color">#4a76e6</color> 
<color name="acp_question_txt_color">#FF3F51B5</color>
<color name="acp_yes_no_txt_color">#FFFF4081</color>

<color name="acp_btn_other_border_color">#848ed2</color>
<color name="acp_btn_background_color_pressed">#333F51B5</color>

<color name="acp_text_view_new_background_color">#FF0000</color>
<color name="acp_text_view_new_text_color">#FFFFFFFF</color>
<color name="acp_no_img_color">#333F51B5</color>			
```

**8)** `Localization:`  Following languages is supporting by the lib - [Supported Languages](https://github.com/hummatli/AppCrossPromoter#localization).  To set localization to app use your own method or if it is static and don't change in program session you can just simply add 		`LocaleUpdater.updateLocale(this, "your_lang");` in the start of your app. For examlpe  `LocaleUpdater.updateLocale(this, "ru");`

**9)** To customize `AppCrossPromoter` UI texts and overide them add these lines to main projects `string.xml` and set them values.   
To help translators there prefixes on the name of strings
* < command verb (actions)> - These are commands verbs. Meaninaction on UI , dialogs
* < adjective > - adjectives

```xml
<!-- * command verb--> <string name="cmnd_verb_acp_close">Close</string>
<string name="acp_dlg_title">Recommended</string>
<string name="acp_text_google_play">Open in Google Play</string>
<string name="acp_info_version">Version</string>
<string name="acp_internet_update_error">Error, please check internet connection and try again.</string>
<!-- * command verb--> <string name="cmnd_verb_acp_open_program">Open</string>
<!-- * command verb--> <string name="cmnd_verb_acp_install_program">Install</string>
<!-- * command verb--><string name="cmnd_verb_acp_refresh_btn">Retry</string>
<string name="acp_free_aps">Recommended applications</string>
<!-- * adjective--><string name="adjective_acp_new_text">New</string>
<string name="acp_updated_text">Updated</string>

<string name="acp_dlg_exit_question">Do you want to exit?</string>
<!-- * command verb--><string name="cmnd_verb_acp_dlg_exit_positive_btn_txt">Exit</string>
<!-- * command verb--><string name="cmnd_verb_acp_dlg_exit_negativ_btn_txt">Stay</string>
    
<string name="acp_dlg_exit_btn_more_txt_1">Applications</string>
<string name="acp_dlg_exit_btn_more_txt_2">Detailed</string>

<string name="acp_info_popup_text">AppCrossPromoter library</string>
<string name="acp_play_service_not_found">Install Google Play Services to install application</string>
```
**Note** You can even customize dialogs in your application. Copy `layout/acp_dialog_programs.xml`,  `layout/acp_dialog_exit.xml`files and put in your layot dir and customize  them as you want. But keep view ids as they are. They will overide older ones from library. 
 
**10)** As modul takes information from web servcie you need add `INTERNET` permission to main project.
```xml
<uses-permission android:name="android.permission.INTERNET" />
```

