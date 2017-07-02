<p><strong>1)</strong> To import library(to downlaod) to you project add following lines to project's <code>build.gradle</code> file. The last stable version is <code>2.1.6</code></p>
<pre><code>dependencies {
    compile 'com.mobapphome.library:mah-ads:2.1.6'
}
</code></pre>
<p><strong>2)</strong> Declare your global variable on the MainActivity</p>
<ul>
<li>Java:</li>
</ul>
<pre><code class="language-java">MAHAdsController mahAdsController;
</code></pre>
<p><strong>3)</strong> Create instance and call init() in  <code>onCreate()</code> of MainActivity. Check url to point your services root path.  <code>init()</code> method has different variations with different arguments.</p>
<ul>
<li>Java:</li>
</ul>
<pre><code class="language-java">@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    mahAdsController = MAHAdsController.getInstance();
    mahAdsController.init(this, savedInstanceState, &quot;https://project-943403214286171762.firebaseapp.com/mah_ads_dir/&quot;,
        &quot;github_apps_prg_version.json&quot;, &quot;github_apps_prg_list.json&quot;)
}
</code></pre>
<p><strong>4)</strong> Call <code>onSaveInstanceState(outState)</code> to prevent request service again on recreating of activity</p>
<ul>
<li>Java:</li>
</ul>
<pre><code class="language-java">@Override
protected void onSaveInstanceState(Bundle outState) {
    super.onSaveInstanceState(outState);
    mahAdsController.onSaveInstanceState(outState);
}
</code></pre>
<p><strong>5)</strong> Call <code>callExitDialog()</code> when your app quits. It opens <code>MAHAdsDlgExit</code> dilog. <code>callExitDialog()</code> method has three variation with different arguments.  By the help oh this arguments you can customize <code>Info button</code> on the upper right corner of dilog.</p>
<ul>
<li>Java:</li>
</ul>
<pre><code class="language-java">public void onBackPressed() {
    mahAdsController.callExitDialog(activity);
}
</code></pre>
<p><strong>Note:</strong> To implement <code>MAHAdsDlgExit</code> Dialog's <code>onYes()</code>, <code>onNo()</code>, <code>onExitWithoutExitDlg()</code> , <code>onEventHappened(String eventStr)</code> your main activity has to implement <code>MAHAdsExitListener</code>. Otherwise it will through <code>ClassCastExeption</code>. <code>&quot;Your activity must implement MAHAdsExitListener&quot;</code></p>
<ul>
<li>Java:</li>
</ul>
<pre><code class="language-java">public class MainActivity extends AppCompatActivity implements MAHAdsExitListener{
    @Override
    public void onYes() {}

    @Override
    public void onNo() {}
    
    @Override
    public void onExitWithoutExitDlg() {}

    @Override
    public void onEventHappened(String eventStr) {}
}
</code></pre>
<p><strong>6)</strong> To open <code>MAHAdsDlgPrograms</code> call <code>callProgramsDialog()</code>. In library sample it has added to menu. <code>callProgramsDialog()</code> method has three variation with different arguments.  By the help oh this arguments you can customize <code>Info button</code> on the upper right corner of dilog.</p>
<ul>
<li>Java:</li>
</ul>
<pre><code class="language-java">    mahAdsController.callProgramsDialog(activity);
</code></pre>
<p><strong>7)</strong> To customize <code>MAHAds</code> dialog UI and overide colors set these values on your main projects <code>color.xml</code> file</p>
<pre><code class="language-xml">&lt;color name=&quot;mah_ads_window_background_color&quot;&gt;#FFFFFFFF&lt;/color&gt;
&lt;color name=&quot;mah_ads_title_bar_color&quot;&gt;#FF3F51B5&lt;/color&gt;
&lt;!--new--&gt; &lt;color name=&quot;mah_ads_title_bar_text_color&quot;&gt;#ffffff&lt;/color&gt; 
&lt;color name=&quot;mah_ads_colorAccent&quot;&gt;#FFFF4081&lt;/color&gt;

&lt;color name=&quot;mah_ads_all_and_btn_text_color&quot;&gt;#FF3F51B5&lt;/color&gt;
&lt;!--new--&gt; &lt;color name=&quot;mah_ads_no_image_color&quot;&gt;#3F51B5&lt;/color&gt;
&lt;!--new--&gt; &lt;color name=&quot;mah_ads_program_item_desc_text_color&quot;&gt;#4a76e6&lt;/color&gt; 
&lt;color name=&quot;mah_ads_question_txt_color&quot;&gt;#FF3F51B5&lt;/color&gt;
&lt;color name=&quot;mah_ads_yes_no_txt_color&quot;&gt;#FFFF4081&lt;/color&gt;

&lt;color name=&quot;mah_ads_btn_other_border_color&quot;&gt;#848ed2&lt;/color&gt;
&lt;color name=&quot;mah_ads_btn_background_color_pressed&quot;&gt;#333F51B5&lt;/color&gt;

&lt;color name=&quot;mah_ads_text_view_new_background_color&quot;&gt;#FF0000&lt;/color&gt;
&lt;color name=&quot;mah_ads_text_view_new_text_color&quot;&gt;#FFFFFFFF&lt;/color&gt;
&lt;color name=&quot;mah_ads_no_img_color&quot;&gt;#333F51B5&lt;/color&gt;            
</code></pre>
<p><strong>8)</strong> <code>Localization:</code>  Following languages is supporting by the lib - <a href="https://github.com/hummatli/MAHAds#localization">Supported Languages</a>.  To set localization to app use your own method or if it is static and don't change in program session you can just simply add       <code>LocaleUpdater.updateLocale(this, &quot;your_lang&quot;);</code> in the start of your app. For examlpe  <code>LocaleUpdater.updateLocale(this, &quot;ru&quot;);</code></p>
<p><strong>9)</strong> To customize <code>MAHAds</code> UI texts and overide them add these lines to main projects <code>string.xml</code> and set them values.<br />
To help translators there prefixes on the name of strings</p>
<ul>
<li>&lt; command verb (actions)&gt; - These are commands verbs. Meaninaction on UI , dialogs</li>
<li>&lt; adjective &gt; - adjectives</li>
</ul>
<pre><code class="language-xml">&lt;!-- * command verb--&gt; &lt;string name=&quot;cmnd_verb_mah_ads_close&quot;&gt;Close&lt;/string&gt;
&lt;string name=&quot;mah_ads_dlg_title&quot;&gt;Recommended&lt;/string&gt;
&lt;string name=&quot;mah_ads_text_google_play&quot;&gt;Open in Google Play&lt;/string&gt;
&lt;string name=&quot;mah_ads_info_version&quot;&gt;Version&lt;/string&gt;
&lt;string name=&quot;mah_ads_internet_update_error&quot;&gt;Error, please check internet connection and try again.&lt;/string&gt;
&lt;!-- * command verb--&gt; &lt;string name=&quot;cmnd_verb_mah_ads_open_program&quot;&gt;Open&lt;/string&gt;
&lt;!-- * command verb--&gt; &lt;string name=&quot;cmnd_verb_mah_ads_install_program&quot;&gt;Install&lt;/string&gt;
&lt;!-- * command verb--&gt;&lt;string name=&quot;cmnd_verb_mah_ads_refresh_btn&quot;&gt;Retry&lt;/string&gt;
&lt;string name=&quot;mah_ads_free_aps&quot;&gt;Recommended applications&lt;/string&gt;
&lt;!-- * adjective--&gt;&lt;string name=&quot;adjective_mah_ads_new_text&quot;&gt;New&lt;/string&gt;
&lt;string name=&quot;mah_ads_updated_text&quot;&gt;Updated&lt;/string&gt;

&lt;string name=&quot;mah_ads_dlg_exit_question&quot;&gt;Do you want to exit?&lt;/string&gt;
&lt;!-- * command verb--&gt;&lt;string name=&quot;cmnd_verb_mah_ads_dlg_exit_positive_btn_txt&quot;&gt;Exit&lt;/string&gt;
&lt;!-- * command verb--&gt;&lt;string name=&quot;cmnd_verb_mah_ads_dlg_exit_negativ_btn_txt&quot;&gt;Stay&lt;/string&gt;
    
&lt;string name=&quot;mah_ads_dlg_exit_btn_more_txt_1&quot;&gt;Applications&lt;/string&gt;
&lt;string name=&quot;mah_ads_dlg_exit_btn_more_txt_2&quot;&gt;Detailed&lt;/string&gt;

&lt;string name=&quot;mah_ads_info_popup_text&quot;&gt;MAHAds library&lt;/string&gt;
&lt;string name=&quot;mah_ads_play_service_not_found&quot;&gt;Install Google Play Services to install application&lt;/string&gt;
</code></pre>
<p><strong>Note</strong> You can even customize dialogs in your application. Copy <code>layout/mah_ads_dialog_programs.xml</code>,  <code>layout/mah_ads_dialog_exit.xml</code>files and put in your layot dir and customize  them as you want. But keep view ids as they are. They will overide older ones from library.</p>
<p><strong>10)</strong> As modul takes information from web servcie you need add <code>INTERNET</code> permission to main project.</p>
<pre><code class="language-xml">&lt;uses-permission android:name=&quot;android.permission.INTERNET&quot; /&gt;
</code></pre>
