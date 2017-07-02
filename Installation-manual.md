**1)** To import library(to downlaod) to you project add following lines to project's `build.gradle` file. The last stable version is `2.1.6`

```
dependencies {
    compile 'com.mobapphome.library:mah-ads:2.1.6'
}
```

**2)** Declare your global variable on the MainActivity  
> Kotlin:
```kotlin
var mahAdsController: MAHAdsController? = null
```
> Java:
```java
MAHAdsController mahAdsController;
```
**3)** Create instance and call init() in  `onCreate()` of MainActivity. Check url to point your services root path.  `init()` method has different variations with different arguments.  
> Kotlin: 
```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    mahAdsController = MAHAdsController.instance
    mahAdsController!!.init(this, savedInstanceState, "https://project-943403214286171762.firebaseapp.com/mah_ads_dir/",
                "github_apps_prg_version.json", "github_apps_prg_list.json")
}
```
> Java: 
```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    mahAdsController = MAHAdsController.getInstance();
    mahAdsController.init(this, savedInstanceState, "https://project-943403214286171762.firebaseapp.com/mah_ads_dir/",
        "github_apps_prg_version.json", "github_apps_prg_list.json")
}
```

**4)** Call `onSaveInstanceState(outState)` to prevent request service again on recreating of activity 
> Kotlin: 
```kotlin
@Override
protected void onSaveInstanceState(Bundle outState) {
    super.onSaveInstanceState(outState);
    mahAdsController.onSaveInstanceState(outState);
}
```
> Java: 
```java
@Override
protected void onSaveInstanceState(Bundle outState) {
    super.onSaveInstanceState(outState);
    mahAdsController.onSaveInstanceState(outState);
}
```

**5)** Call `callExitDialog()` when your app quits. It opens `MAHAdsDlgExit` dilog. `callExitDialog()` method has three variation with different arguments.  By the help oh this arguments you can customize `Info button` on the upper right corner of dilog.
> Kotlin:
```kotlin
public void onBackPressed() {
    mahAdsController.callExitDialog(activity);
}
```
> Java:
```java
public void onBackPressed() {
    mahAdsController.callExitDialog(activity);
}
```
**Note:** To implement `MAHAdsDlgExit` Dialog's `onYes()`, `onNo()`, `onExitWithoutExitDlg()` , `onEventHappened(String eventStr)` your main activity has to implement `MAHAdsExitListener`. Otherwise it will through `ClassCastExeption`. `"Your activity must implement MAHAdsExitListener"` 
> Kotlin:
```kotlin
public class MainActivity extends AppCompatActivity implements MAHAdsExitListener{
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
> Java:
```java
public class MainActivity extends AppCompatActivity implements MAHAdsExitListener{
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

**6)** To open `MAHAdsDlgPrograms` call `callProgramsDialog()`. In library sample it has added to menu. `callProgramsDialog()` method has three variation with different arguments.  By the help oh this arguments you can customize `Info button` on the upper right corner of dilog. 
> Kotlin:
```kotlin
    mahAdsController.callProgramsDialog(activity);
```
> Java:
```java
    mahAdsController.callProgramsDialog(activity);
```

**7)** To customize `MAHAds` dialog UI and overide colors set these values on your main projects `color.xml` file
```xml
<color name="mah_ads_window_background_color">#FFFFFFFF</color>
<color name="mah_ads_title_bar_color">#FF3F51B5</color>
<!--new--> <color name="mah_ads_title_bar_text_color">#ffffff</color> 
<color name="mah_ads_colorAccent">#FFFF4081</color>

<color name="mah_ads_all_and_btn_text_color">#FF3F51B5</color>
<!--new--> <color name="mah_ads_no_image_color">#3F51B5</color>
<!--new--> <color name="mah_ads_program_item_desc_text_color">#4a76e6</color> 
<color name="mah_ads_question_txt_color">#FF3F51B5</color>
<color name="mah_ads_yes_no_txt_color">#FFFF4081</color>

<color name="mah_ads_btn_other_border_color">#848ed2</color>
<color name="mah_ads_btn_background_color_pressed">#333F51B5</color>

<color name="mah_ads_text_view_new_background_color">#FF0000</color>
<color name="mah_ads_text_view_new_text_color">#FFFFFFFF</color>
<color name="mah_ads_no_img_color">#333F51B5</color>			
```

**8)** `Localization:`  Following languages is supporting by the lib - [Supported Languages](https://github.com/hummatli/MAHAds#localization).  To set localization to app use your own method or if it is static and don't change in program session you can just simply add 		`LocaleUpdater.updateLocale(this, "your_lang");` in the start of your app. For examlpe  `LocaleUpdater.updateLocale(this, "ru");`

**9)** To customize `MAHAds` UI texts and overide them add these lines to main projects `string.xml` and set them values.   
To help translators there prefixes on the name of strings
* < command verb (actions)> - These are commands verbs. Meaninaction on UI , dialogs
* < adjective > - adjectives

```xml
<!-- * command verb--> <string name="cmnd_verb_mah_ads_close">Close</string>
<string name="mah_ads_dlg_title">Recommended</string>
<string name="mah_ads_text_google_play">Open in Google Play</string>
<string name="mah_ads_info_version">Version</string>
<string name="mah_ads_internet_update_error">Error, please check internet connection and try again.</string>
<!-- * command verb--> <string name="cmnd_verb_mah_ads_open_program">Open</string>
<!-- * command verb--> <string name="cmnd_verb_mah_ads_install_program">Install</string>
<!-- * command verb--><string name="cmnd_verb_mah_ads_refresh_btn">Retry</string>
<string name="mah_ads_free_aps">Recommended applications</string>
<!-- * adjective--><string name="adjective_mah_ads_new_text">New</string>
<string name="mah_ads_updated_text">Updated</string>

<string name="mah_ads_dlg_exit_question">Do you want to exit?</string>
<!-- * command verb--><string name="cmnd_verb_mah_ads_dlg_exit_positive_btn_txt">Exit</string>
<!-- * command verb--><string name="cmnd_verb_mah_ads_dlg_exit_negativ_btn_txt">Stay</string>
    
<string name="mah_ads_dlg_exit_btn_more_txt_1">Applications</string>
<string name="mah_ads_dlg_exit_btn_more_txt_2">Detailed</string>

<string name="mah_ads_info_popup_text">MAHAds library</string>
<string name="mah_ads_play_service_not_found">Install Google Play Services to install application</string>
```
**Note** You can even customize dialogs in your application. Copy `layout/mah_ads_dialog_programs.xml`,  `layout/mah_ads_dialog_exit.xml`files and put in your layot dir and customize  them as you want. But keep view ids as they are. They will overide older ones from library. 
 
**10)** As modul takes information from web servcie you need add `INTERNET` permission to main project.
```xml
<uses-permission android:name="android.permission.INTERNET" />
```

