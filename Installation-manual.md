The lib has compiled with the gradle 4.6.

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
**3)** Create an instance and call init() in the `onCreate()` method of the MainActivity. Change the url to the root path of your services. The init()` method has different variations with different arguments.  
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

**4)** Call the `onSaveInstanceState(outState)` method to prevent to request the web service again and again when your activity recreates 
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

**5)** Call the `callExitDialog()` method when your app quits. It opens the `ACPDlgExit` dialog. The `callExitDialog()` method has three variations with different arguments.  By the help of this arguments, you can customize the `Info button` on the upper right corner of `ACPDlgExit` dialog.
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
**Note:** Your main activity has to implement `ACPDlgExit.ACPDlgExitListener` which has the following methods (`onYes()`, `onNo()`, `onExitWithoutExitDlg()` , `onEventHappened(String eventStr)`) that are needed to be overridden, or it will through the `ClassCastExeption`.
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

**6)** To open the dialog of `ACPDlgPrograms`, call the `callProgramsDialog()` method. In the sample app it has added to menu. The `callProgramsDialog()` method has three variations with different arguments.  By the help of this arguments you can customize the `Info button` which is on the upper right corner of the dialog. 
> Kotlin:
```kotlin
    ACPController.callProgramsDialog(activity)
```
> Java:
```java
    acpController.callProgramsDialog(activity);
```

**7)** To customize the UI of the `AppCrossPromoter` dialog and override the colours, add these values too your main project's `color.xml` file.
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

**8)** `Localization:` The following languages are supported by the library - [The supported languages](https://github.com/hummatli/AppCrossPromoter#localization).  To set localization to the app, use your own method or you can just simply add the `LocaleUpdater.updateLocale(this, "your_lang")` method to the start of your app. For instance, `LocaleUpdater.updateLocale(this, "ru")`

**9)** To customize the UI texts of `AppCrossPromoter` and override them, add these lines to the main project's `string.xml` and set them custom values.   
To help translators there are some prefixes on the name of the string variables. For example, 
* < command verb (actions)> - These are the command verbs which mean actions on the UI.
* < adjective > - adjectives.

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
<string name="acp_play_service_not_found">Install the Google Play Services to install the application</string>
```
**Note** You can even customize the dialogs in your application. Copy `layout/acp_dialog_programs.xml`,  `layout/acp_dialog_exit.xml` files and put in your layot directory and customize them as you want, but keep view ids as they are. They will override older ones from the library. 
 
**10)** As the module takes information from the web service, you need to add `INTERNET` permission to the main project's `AndroidManafest.xml` file.
```xml
<uses-permission android:name="android.permission.INTERNET" />
```

