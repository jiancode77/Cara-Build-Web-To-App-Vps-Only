 Ini semua command lengkap tanpa file, tinggal copy paste aja:
 INSTALASI ANDROID BUILD ENVIRONMENT
# ============================================
# 1. UPDATE SYSTEM
# ============================================
sudo apt update && sudo apt upgrade -y
sudo apt install wget unzip git nano -y


# ============================================
# 2. INSTALL JAVA JDK 17
# ============================================
sudo apt install openjdk-17-jdk -y
java -version


# ============================================
# 3. SET JAVA ENVIRONMENT
# ============================================
echo 'export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64' >> ~/.bashrc
echo 'export PATH=$PATH:$JAVA_HOME/bin' >> ~/.bashrc
source ~/.bashrc


# ============================================
# 4. INSTALL ANDROID SDK
# ============================================
mkdir -p ~/android-sdk
cd ~/android-sdk
wget https://dl.google.com/android/repository/commandlinetools-linux-9477386_latest.zip
unzip commandlinetools-linux-9477386_latest.zip
mkdir -p cmdline-tools/latest
mv cmdline-tools/* cmdline-tools/latest/ 2>/dev/null || true


# ============================================
# 5. SET ANDROID ENVIRONMENT
# ============================================
echo 'export ANDROID_HOME=~/android-sdk' >> ~/.bashrc
echo 'export PATH=$PATH:$ANDROID_HOME/cmdline-tools/latest/bin' >> ~/.bashrc
echo 'export PATH=$PATH:$ANDROID_HOME/platform-tools' >> ~/.bashrc
source ~/.bashrc


# ============================================
# 6. INSTALL SDK COMPONENTS
# ============================================
yes | sdkmanager --licenses
sdkmanager "platform-tools" "platforms;android-34" "build-tools;34.0.0"


# ============================================
# 7. INSTALL GRADLE
# ============================================
cd ~
wget https://services.gradle.org/distributions/gradle-8.1-bin.zip
sudo mkdir /opt/gradle
sudo unzip -d /opt/gradle gradle-8.1-bin.zip
echo 'export GRADLE_HOME=/opt/gradle/gradle-8.1' >> ~/.bashrc
echo 'export PATH=$PATH:$GRADLE_HOME/bin' >> ~/.bashrc
source ~/.bashrc
gradle -v


# ============================================
# 8. BUAT SWAP (KALAU RAM KURANG)
# ============================================
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab


# ============================================
# 9. BUAT PROJECT STRUCTURE
# ============================================
cd ~
mkdir -p WebViewBuilder/app/src/main/java/com/webview/builder
mkdir -p WebViewBuilder/app/src/main/res/layout
mkdir -p WebViewBuilder/app/src/main/res/values
mkdir -p WebViewBuilder/app/src/main/res/xml
mkdir -p WebViewBuilder/app/src/main/res/mipmap-hdpi
mkdir -p WebViewBuilder/app/src/main/res/mipmap-mdpi
mkdir -p WebViewBuilder/app/src/main/res/mipmap-xhdpi
mkdir -p WebViewBuilder/app/src/main/res/mipmap-xxhdpi
mkdir -p WebViewBuilder/app/src/main/res/mipmap-xxxhdpi
mkdir -p WebViewBuilder/gradle/wrapper


# ============================================
# 10. CREATE gradle-wrapper.properties
# ============================================
cat > ~/WebViewBuilder/gradle/wrapper/gradle-wrapper.properties << 'EOF'
distributionBase=GRADLE_USER_HOME
distributionPath=wrapper/dists
distributionUrl=https\://services.gradle.org/distributions/gradle-8.1-all.zip
zipStoreBase=GRADLE_USER_HOME
zipStorePath=wrapper/dists
EOF


# ============================================
# 11. CREATE build.gradle (PROJECT)
# ============================================
cat > ~/WebViewBuilder/build.gradle << 'EOF'
buildscript {
    repositories {
        google()
        mavenCentral()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:8.1.0'
    }
}

allprojects {
    repositories {
        google()
        mavenCentral()
    }
}

task clean(type: Delete) {
    delete rootProject.buildDir
}
EOF


# ============================================
# 12. CREATE settings.gradle
# ============================================
cat > ~/WebViewBuilder/settings.gradle << 'EOF'
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}

dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}

rootProject.name = "WebViewBuilder"
include ':app'
EOF


# ============================================
# 13. CREATE gradle.properties
# ============================================
cat > ~/WebViewBuilder/gradle.properties << 'EOF'
org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8
org.gradle.parallel=true
android.useAndroidX=true
android.nonTransitiveRClass=true
org.gradle.caching=true
EOF


# ============================================
# 14. CREATE build.gradle (APP)
# ============================================
cat > ~/WebViewBuilder/app/build.gradle << 'EOF'
plugins {
    id 'com.android.application'
}

android {
    namespace 'com.webview.builder'
    compileSdk 34

    defaultConfig {
        applicationId "com.webview.builder"
        minSdk 21
        targetSdk 34
        versionCode 1
        versionName "1.0"
    }

    buildTypes {
        release {
            minifyEnabled true
            shrinkResources true
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }

    compileOptions {
        sourceCompatibility JavaVersion.VERSION_11
        targetCompatibility JavaVersion.VERSION_11
    }
}

dependencies {
    implementation 'androidx.appcompat:appcompat:1.6.1'
    implementation 'com.google.android.material:material:1.10.0'
    implementation 'androidx.constraintlayout:constraintlayout:2.1.4'
    implementation 'androidx.swiperefreshlayout:swiperefreshlayout:1.1.0'
}
EOF


# ============================================
# 15. CREATE AndroidManifest.xml
# ============================================
cat > ~/WebViewBuilder/app/src/main/AndroidManifest.xml << 'EOF'
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.CAMERA" />
    
    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.WebViewBuilder"
        android:usesCleartextTraffic="true"
        tools:targetApi="31">
        
        <activity
            android:name=".SplashActivity"
            android:exported="true"
            android:theme="@style/SplashTheme">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <activity
            android:name=".MainActivity"
            android:exported="false"
            android:configChanges="orientation|screenSize|keyboardHidden"
            android:windowSoftInputMode="adjustResize" />
            
    </application>
</manifest>
EOF


# ============================================
# 16. CREATE MainActivity.java
# ============================================
cat > ~/WebViewBuilder/app/src/main/java/com/webview/builder/MainActivity.java << 'EOF'
package com.webview.builder;

import android.Manifest;
import android.annotation.SuppressLint;
import android.content.pm.PackageManager;
import android.graphics.Bitmap;
import android.net.Uri;
import android.os.Build;
import android.os.Bundle;
import android.view.KeyEvent;
import android.view.View;
import android.webkit.ValueCallback;
import android.webkit.WebChromeClient;
import android.webkit.WebSettings;
import android.webkit.WebView;
import android.webkit.WebViewClient;
import android.widget.ProgressBar;
import android.widget.Toast;

import androidx.activity.result.ActivityResultLauncher;
import androidx.activity.result.contract.ActivityResultContracts;
import androidx.appcompat.app.AppCompatActivity;
import androidx.core.app.ActivityCompat;
import androidx.core.content.ContextCompat;
import androidx.swiperefreshlayout.widget.SwipeRefreshLayout;

public class MainActivity extends AppCompatActivity {

    private WebView webView;
    private ProgressBar progressBar;
    private SwipeRefreshLayout swipeRefreshLayout;
    
    // GANTI URL WEBSITE DI SINI!
    private static final String WEBSITE_URL = "https://www.google.com";
    
    private ValueCallback<Uri[]> uploadMessage;
    private final ActivityResultLauncher<String> fileChooserLauncher = 
        registerForActivityResult(new ActivityResultContracts.GetContent(), uri -> {
            if (uploadMessage != null) {
                uploadMessage.onReceiveValue(uri != null ? new Uri[]{uri} : null);
                uploadMessage = null;
            }
        });

    @SuppressLint("SetJavaScriptEnabled")
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        webView = findViewById(R.id.webView);
        progressBar = findViewById(R.id.progressBar);
        swipeRefreshLayout = findViewById(R.id.swipeRefreshLayout);

        requestPermissions();
        setupWebView();

        swipeRefreshLayout.setOnRefreshListener(() -> {
            webView.reload();
            swipeRefreshLayout.setRefreshing(false);
        });

        webView.loadUrl(WEBSITE_URL);
    }

    private void setupWebView() {
        WebSettings webSettings = webView.getSettings();
        webSettings.setJavaScriptEnabled(true);
        webSettings.setDomStorageEnabled(true);
        webSettings.setDatabaseEnabled(true);
        webSettings.setSupportZoom(true);
        webSettings.setBuiltInZoomControls(true);
        webSettings.setDisplayZoomControls(false);
        webSettings.setAllowFileAccess(true);
        webSettings.setAllowContentAccess(true);
        webSettings.setCacheMode(WebSettings.LOAD_DEFAULT);
        webSettings.setAppCacheEnabled(true);
        
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.LOLLIPOP) {
            webSettings.setMixedContentMode(WebSettings.MIXED_CONTENT_ALWAYS_ALLOW);
        }

        webView.setWebViewClient(new WebViewClient() {
            @Override
            public void onPageStarted(WebView view, String url, Bitmap favicon) {
                super.onPageStarted(view, url, favicon);
                progressBar.setVisibility(View.VISIBLE);
            }

            @Override
            public void onPageFinished(WebView view, String url) {
                super.onPageFinished(view, url);
                progressBar.setVisibility(View.GONE);
            }

            @Override
            public void onReceivedError(WebView view, int errorCode, String description, String failingUrl) {
                super.onReceivedError(view, errorCode, description, failingUrl);
                Toast.makeText(MainActivity.this, "Error: " + description, Toast.LENGTH_SHORT).show();
            }
        });

        webView.setWebChromeClient(new WebChromeClient() {
            @Override
            public void onProgressChanged(WebView view, int newProgress) {
                progressBar.setProgress(newProgress);
            }

            @Override
            public boolean onShowFileChooser(WebView webView, ValueCallback<Uri[]> filePathCallback,
                                            FileChooserParams fileChooserParams) {
                if (uploadMessage != null) {
                    uploadMessage.onReceiveValue(null);
                }
                uploadMessage = filePathCallback;
                fileChooserLauncher.launch("*/*");
                return true;
            }
        });
    }

    private void requestPermissions() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
            if (ContextCompat.checkSelfPermission(this, Manifest.permission.CAMERA) 
                    != PackageManager.PERMISSION_GRANTED) {
                ActivityCompat.requestPermissions(this,
                        new String[]{Manifest.permission.CAMERA}, 100);
            }
        }
    }

    @Override
    public boolean onKeyDown(int keyCode, KeyEvent event) {
        if (keyCode == KeyEvent.KEYCODE_BACK && webView.canGoBack()) {
            webView.goBack();
            return true;
        }
        return super.onKeyDown(keyCode, event);
    }

    @Override
    protected void onDestroy() {
        if (webView != null) {
            webView.destroy();
        }
        super.onDestroy();
    }
}
EOF


# ============================================
# 17. CREATE SplashActivity.java
# ============================================
cat > ~/WebViewBuilder/app/src/main/java/com/webview/builder/SplashActivity.java << 'EOF'
package com.webview.builder;

import android.content.Intent;
import android.os.Bundle;
import android.os.Handler;
import android.os.Looper;

import androidx.appcompat.app.AppCompatActivity;

public class SplashActivity extends AppCompatActivity {

    private static final int SPLASH_DELAY = 2000;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_splash);

        new Handler(Looper.getMainLooper()).postDelayed(() -> {
            Intent intent = new Intent(SplashActivity.this, MainActivity.class);
            startActivity(intent);
            finish();
        }, SPLASH_DELAY);
    }
}
EOF


# ============================================
# 18. CREATE activity_main.xml
# ============================================
cat > ~/WebViewBuilder/app/src/main/res/layout/activity_main.xml << 'EOF'
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout 
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <ProgressBar
        android:id="@+id/progressBar"
        style="?android:attr/progressBarStyleHorizontal"
        android:layout_width="match_parent"
        android:layout_height="3dp"
        android:max="100"
        android:progressTint="@color/colorPrimary"
        app:layout_constraintTop_toTopOf="parent" />

    <androidx.swiperefreshlayout.widget.SwipeRefreshLayout
        android:id="@+id/swipeRefreshLayout"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        app:layout_constraintTop_toBottomOf="@id/progressBar"
        app:layout_constraintBottom_toBottomOf="parent">

        <WebView
            android:id="@+id/webView"
            android:layout_width="match_parent"
            android:layout_height="match_parent" />

    </androidx.swiperefreshlayout.widget.SwipeRefreshLayout>

</androidx.constraintlayout.widget.ConstraintLayout>
EOF


# ============================================
# 19. CREATE activity_splash.xml
# ============================================
cat > ~/WebViewBuilder/app/src/main/res/layout/activity_splash.xml << 'EOF'
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout 
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@color/colorPrimary"
    android:gravity="center">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_centerInParent="true"
        android:text="@string/app_name"
        android:textColor="@android:color/white"
        android:textSize="32sp"
        android:textStyle="bold" />

    <ProgressBar
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_alignParentBottom="true"
        android:layout_centerHorizontal="true"
        android:layout_marginBottom="50dp"
        android:indeterminateTint="@android:color/white" />

</RelativeLayout>
EOF


# ============================================
# 20. CREATE strings.xml
# ============================================
cat > ~/WebViewBuilder/app/src/main/res/values/strings.xml << 'EOF'
<resources>
    <string name="app_name">My WebView App</string>
</resources>
EOF


# ============================================
# 21. CREATE colors.xml
# ============================================
cat > ~/WebViewBuilder/app/src/main/res/values/colors.xml << 'EOF'
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <color name="colorPrimary">#6200EE</color>
    <color name="colorPrimaryDark">#3700B3</color>
    <color name="colorAccent">#03DAC5</color>
    <color name="white">#FFFFFF</color>
    <color name="black">#000000</color>
</resources>
EOF


# ============================================
# 22. CREATE styles.xml
# ============================================
cat > ~/WebViewBuilder/app/src/main/res/values/styles.xml << 'EOF'
<resources>
    <style name="Theme.WebViewBuilder" parent="Theme.MaterialComponents.DayNight.DarkActionBar">
        <item name="colorPrimary">@color/colorPrimary</item>
        <item name="colorPrimaryDark">@color/colorPrimaryDark</item>
        <item name="colorAccent">@color/colorAccent</item>
    </style>

    <style name="SplashTheme" parent="Theme.AppCompat.NoActionBar">
        <item name="android:windowBackground">@color/colorPrimary</item>
        <item name="android:statusBarColor">@color/colorPrimary</item>
    </style>
</resources>
EOF


# ============================================
# 23. CREATE proguard-rules.pro
# ============================================
cat > ~/WebViewBuilder/app/proguard-rules.pro << 'EOF'
-keepattributes JavascriptInterface
-keepattributes *Annotation*
-keep class android.webkit.** { *; }
-dontwarn android.webkit.**
-keep class androidx.** { *; }
-keep interface androidx.** { *; }
-keepclassmembers class * {
    @android.webkit.JavascriptInterface <methods>;
}
-keepattributes SourceFile,LineNumberTable
EOF


# ============================================
# 24. CREATE backup_rules.xml
# ============================================
cat > ~/WebViewBuilder/app/src/main/res/xml/backup_rules.xml << 'EOF'
<?xml version="1.0" encoding="utf-8"?>
<full-backup-content>
    <exclude domain="sharedpref" path="." />
</full-backup-content>
EOF


# ============================================
# 25. CREATE data_extraction_rules.xml
# ============================================
cat > ~/WebViewBuilder/app/src/main/res/xml/data_extraction_rules.xml << 'EOF'
<?xml version="1.0" encoding="utf-8"?>
<data-extraction-rules>
    <cloud-backup>
        <exclude domain="sharedpref" path="." />
    </cloud-backup>
</data-extraction-rules>
EOF


# ============================================
# 26. CREATE gradlew
# ============================================
cd ~/WebViewBuilder
gradle wrapper


# ============================================
# 27. GANTI URL & NAMA APP (EDIT SESUAI KEBUTUHAN)
# ============================================
# Ganti URL website
nano ~/WebViewBuilder/app/src/main/java/com/webview/builder/MainActivity.java
# Edit line: private static final String WEBSITE_URL = "https://www.google.com";

# Ganti nama app
nano ~/WebViewBuilder/app/src/main/res/values/strings.xml
# Edit: <string name="app_name">My WebView App</string>


# ============================================
# 28. BUILD APK!
# ============================================
cd ~/WebViewBuilder
chmod +x gradlew
./gradlew clean
./gradlew assembleRelease


# ============================================
# 29. CEK APK
# ============================================
ls -lh ~/WebViewBuilder/app/build/outputs/apk/release/


# ============================================
# 30. DOWNLOAD APK (SETUP WEB SERVER)
# ============================================
sudo apt install nginx -y
sudo cp ~/WebViewBuilder/app/build/outputs/apk/release/app-release.apk /var/www/html/myapp.apk
echo "Download APK: http://$(curl -s ifconfig.me)/myapp.apk"
🎯 COMMAND CEPAT (SETELAH SETUP):
# Ganti URL website
sed -i 's|private static final String WEBSITE_URL = ".*"|private static final String WEBSITE_URL = "https://tokoku.com"|g' ~/WebViewBuilder/app/src/main/java/com/webview/builder/MainActivity.java

# Ganti nama app
sed -i 's|<string name="app_name">.*</string>|<string name="app_name">Toko Saya</string>|g' ~/WebViewBuilder/app/src/main/res/values/strings.xml

# Build APK
cd ~/WebViewBuilder && ./gradlew clean assembleRelease

# Copy ke web
sudo cp ~/WebViewBuilder/app/build/outputs/apk/release/app-release.apk /var/www/html/myapp.apk

# Tampilkan link download
echo "Download: http://$(curl -s ifconfig.me)/myapp.apk"
💡 ONE-LINE BUILD SCRIPT:
# Simpan script ini sebagai build.sh
cat > ~/build-apk.sh << 'SCRIPT'
#!/bin/bash
URL=$1
APPNAME=$2

if [ -z "$URL" ] || [ -z "$APPNAME" ]; then
    echo "Usage: ./build-apk.sh <URL> <AppName>"
    echo "Example: ./build-apk.sh https://google.com 'My App'"
    exit 1
fi

sed -i "s|private static final String WEBSITE_URL = \".*\"|private static final String WEBSITE_URL = \"$URL\"|g" ~/WebViewBuilder/app/src/main/java/com/webview/builder/MainActivity.java
sed -i "s|<string name=\"app_name\">.*</string>|<string name=\"app_name\">$APPNAME</string>|g" ~/WebViewBuilder/app/src/main/res/values/strings.xml

cd ~/WebViewBuilder
./gradlew clean assembleRelease

sudo cp ~/WebViewBuilder/app/build/outputs/apk/release/app-release.apk /var/www/html/myapp-latest.apk
echo "✅ Build success! Download: http://$(curl -s ifconfig.me)/myapp-latest.apk"
SCRIPT

chmod +x ~/build-apk.sh
Cara pakai:
~/build-apk.sh https://tokoku.com "Toko Saya"
Selesai! Tinggal copy paste command di atas satu per satu atau sekaligus


# ============================================
# 1. CEK GRADLE TERINSTALL
# ============================================
gradle -v


# ============================================
# 2. GENERATE GRADLEW WRAPPER
# ============================================
cd ~/WebViewBuilder
gradle wrapper --gradle-version 8.1


# ============================================
# 3. CEK GRADLEW SUDAH ADA
# ============================================
ls -la | grep gradlew
# Harus muncul: gradlew dan gradlew.bat


# ============================================
# 4. CHMOD GRADLEW
# ============================================
chmod +x gradlew


# ============================================
# 5. BUILD APK
# ============================================
./gradlew clean
./gradlew assembleRelease --stacktrace


# ============================================
# 6. CEK APK HASIL BUILD
# ============================================
find . -name "*.apk"

konflik di build.gradle. Fix dengan command ini:
# ============================================
# FIX build.gradle (PROJECT)
# ============================================
cat > ~/WebViewBuilder/build.gradle << 'EOF'
buildscript {
    repositories {
        google()
        mavenCentral()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:8.1.0'
    }
}

task clean(type: Delete) {
    delete rootProject.buildDir
}
EOF


# ============================================
# FIX settings.gradle
# ============================================
cat > ~/WebViewBuilder/settings.gradle << 'EOF'
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}

dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.PREFER_SETTINGS)
    repositories {
        google()
        mavenCentral()
    }
}

rootProject.name = "WebViewBuilder"
include ':app'
EOF


# ============================================
# GENERATE WRAPPER
# ============================================
cd ~/WebViewBuilder
gradle wrapper --gradle-version 8.1


# ============================================
# BUILD APK
# ============================================
./gradlew clean
./gradlew assembleRelease --stacktrace
Kalau masih error, coba pakai gradle langsung:
cd ~/WebViewBuilder
gradle clean
gradle assembleRelease --stacktrace

Error karena icon launcher belum ada! Fix dengan command ini:
# ============================================
# BUAT ICON LAUNCHER SEDERHANA
# ============================================

# Install ImageMagick untuk generate icon
sudo apt install imagemagick -y

# Generate icon sederhana (warna solid)
cd ~/WebViewBuilder/app/src/main/res

# Buat icon untuk semua resolusi
convert -size 192x192 xc:#6200EE mipmap-xxxhdpi/ic_launcher.png
convert -size 144x144 xc:#6200EE mipmap-xxhdpi/ic_launcher.png
convert -size 96x96 xc:#6200EE mipmap-xhdpi/ic_launcher.png
convert -size 72x72 xc:#6200EE mipmap-hdpi/ic_launcher.png
convert -size 48x48 xc:#6200EE mipmap-mdpi/ic_launcher.png

# Buat ic_launcher_round (sama aja)
convert -size 192x192 xc:#6200EE mipmap-xxxhdpi/ic_launcher_round.png
convert -size 144x144 xc:#6200EE mipmap-xxhdpi/ic_launcher_round.png
convert -size 96x96 xc:#6200EE mipmap-xhdpi/ic_launcher_round.png
convert -size 72x72 xc:#6200EE mipmap-hdpi/ic_launcher_round.png
convert -size 48x48 xc:#6200EE mipmap-mdpi/ic_launcher_round.png

# BUILD APK LAGI
cd ~/WebViewBuilder
./gradlew clean
./gradlew assembleRelease
Atau kalau ImageMagick ga bisa, pakai cara ini (download icon default):
# ============================================
# DOWNLOAD ICON DEFAULT ANDROID
# ============================================
cd ~/WebViewBuilder/app/src/main/res

# Download icon dari Android SDK
cp $ANDROID_HOME/platforms/android-34/data/res/drawable-mdpi/sym_def_app_icon.png mipmap-mdpi/ic_launcher.png 2>/dev/null || echo "Skip mdpi"
cp $ANDROID_HOME/platforms/android-34/data/res/drawable-hdpi/sym_def_app_icon.png mipmap-hdpi/ic_launcher.png 2>/dev/null || echo "Skip hdpi"
cp $ANDROID_HOME/platforms/android-34/data/res/drawable-xhdpi/sym_def_app_icon.png mipmap-xhdpi/ic_launcher.png 2>/dev/null || echo "Skip xhdpi"
cp $ANDROID_HOME/platforms/android-34/data/res/drawable-xxhdpi/sym_def_app_icon.png mipmap-xxhdpi/ic_launcher.png 2>/dev/null || echo "Skip xxhdpi"
cp $ANDROID_HOME/platforms/android-34/data/res/drawable-xxxhdpi/sym_def_app_icon.png mipmap-xxxhdpi/ic_launcher.png 2>/dev/null || echo "Skip xxxhdpi"

# Copy untuk round
cp mipmap-mdpi/ic_launcher.png mipmap-mdpi/ic_launcher_round.png
cp mipmap-hdpi/ic_launcher.png mipmap-hdpi/ic_launcher_round.png
cp mipmap-xhdpi/ic_launcher.png mipmap-xhdpi/ic_launcher_round.png
cp mipmap-xxhdpi/ic_launcher.png mipmap-xxhdpi/ic_launcher_round.png
cp mipmap-xxxhdpi/ic_launcher.png mipmap-xxxhdpi/ic_launcher_round.png

# BUILD
cd ~/WebViewBuilder
./gradlew assembleRelease
Atau cara PALING MUDAH, edit AndroidManifest.xml pakai icon text saja:
# ============================================
# HAPUS ICON REQUIREMENT
# ============================================
cat > ~/WebViewBuilder/app/src/main/AndroidManifest.xml << 'EOF'
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.CAMERA" />
    
    <application
        android:allowBackup="true"
        android:label="@string/app_name"
        android:supportsRtl="true"
        android:theme="@style/Theme.WebViewBuilder"
        android:usesCleartextTraffic="true"
        tools:targetApi="31">
        
        <activity
            android:name=".SplashActivity"
            android:exported="true"
            android:theme="@style/SplashTheme">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <activity
            android:name=".MainActivity"
            android:exported="false"
            android:configChanges="orientation|screenSize|keyboardHidden"
            android:windowSoftInputMode="adjustResize" />
            
    </application>
</manifest>
EOF

# BUILD
cd ~/WebViewBuilder
./gradlew clean
./gradlew assembleRelease

method deprecated di MainActivity.java. Fix dengan hapus line yang error:
# ============================================
# FIX MainActivity.java (Hapus deprecated method)
# ============================================
cat > ~/WebViewBuilder/app/src/main/java/com/webview/builder/MainActivity.java << 'EOF'
package com.webview.builder;

import android.Manifest;
import android.annotation.SuppressLint;
import android.content.pm.PackageManager;
import android.graphics.Bitmap;
import android.net.Uri;
import android.os.Build;
import android.os.Bundle;
import android.view.KeyEvent;
import android.view.View;
import android.webkit.ValueCallback;
import android.webkit.WebChromeClient;
import android.webkit.WebSettings;
import android.webkit.WebView;
import android.webkit.WebViewClient;
import android.widget.ProgressBar;
import android.widget.Toast;

import androidx.activity.result.ActivityResultLauncher;
import androidx.activity.result.contract.ActivityResultContracts;
import androidx.appcompat.app.AppCompatActivity;
import androidx.core.app.ActivityCompat;
import androidx.core.content.ContextCompat;
import androidx.swiperefreshlayout.widget.SwipeRefreshLayout;

public class MainActivity extends AppCompatActivity {

    private WebView webView;
    private ProgressBar progressBar;
    private SwipeRefreshLayout swipeRefreshLayout;
    
    // GANTI URL WEBSITE DI SINI!
    private static final String WEBSITE_URL = "https://www.google.com";
    
    private ValueCallback<Uri[]> uploadMessage;
    private final ActivityResultLauncher<String> fileChooserLauncher = 
        registerForActivityResult(new ActivityResultContracts.GetContent(), uri -> {
            if (uploadMessage != null) {
                uploadMessage.onReceiveValue(uri != null ? new Uri[]{uri} : null);
                uploadMessage = null;
            }
        });

    @SuppressLint("SetJavaScriptEnabled")
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        webView = findViewById(R.id.webView);
        progressBar = findViewById(R.id.progressBar);
        swipeRefreshLayout = findViewById(R.id.swipeRefreshLayout);

        requestPermissions();
        setupWebView();

        swipeRefreshLayout.setOnRefreshListener(() -> {
            webView.reload();
            swipeRefreshLayout.setRefreshing(false);
        });

        webView.loadUrl(WEBSITE_URL);
    }

    private void setupWebView() {
        WebSettings webSettings = webView.getSettings();
        webSettings.setJavaScriptEnabled(true);
        webSettings.setDomStorageEnabled(true);
        webSettings.setDatabaseEnabled(true);
        webSettings.setSupportZoom(true);
        webSettings.setBuiltInZoomControls(true);
        webSettings.setDisplayZoomControls(false);
        webSettings.setAllowFileAccess(true);
        webSettings.setAllowContentAccess(true);
        webSettings.setCacheMode(WebSettings.LOAD_DEFAULT);
        
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.LOLLIPOP) {
            webSettings.setMixedContentMode(WebSettings.MIXED_CONTENT_ALWAYS_ALLOW);
        }

        webView.setWebViewClient(new WebViewClient() {
            @Override
            public void onPageStarted(WebView view, String url, Bitmap favicon) {
                super.onPageStarted(view, url, favicon);
                progressBar.setVisibility(View.VISIBLE);
            }

            @Override
            public void onPageFinished(WebView view, String url) {
                super.onPageFinished(view, url);
                progressBar.setVisibility(View.GONE);
            }

            @Override
            public void onReceivedError(WebView view, int errorCode, String description, String failingUrl) {
                super.onReceivedError(view, errorCode, description, failingUrl);
                Toast.makeText(MainActivity.this, "Error: " + description, Toast.LENGTH_SHORT).show();
            }
        });

        webView.setWebChromeClient(new WebChromeClient() {
            @Override
            public void onProgressChanged(WebView view, int newProgress) {
                progressBar.setProgress(newProgress);
            }

            @Override
            public boolean onShowFileChooser(WebView webView, ValueCallback<Uri[]> filePathCallback,
                                            FileChooserParams fileChooserParams) {
                if (uploadMessage != null) {
                    uploadMessage.onReceiveValue(null);
                }
                uploadMessage = filePathCallback;
                fileChooserLauncher.launch("*/*");
                return true;
            }
        });
    }

    private void requestPermissions() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
            if (ContextCompat.checkSelfPermission(this, Manifest.permission.CAMERA) 
                    != PackageManager.PERMISSION_GRANTED) {
                ActivityCompat.requestPermissions(this,
                        new String[]{Manifest.permission.CAMERA}, 100);
            }
        }
    }

    @Override
    public boolean onKeyDown(int keyCode, KeyEvent event) {
        if (keyCode == KeyEvent.KEYCODE_BACK && webView.canGoBack()) {
            webView.goBack();
            return true;
        }
        return super.onKeyDown(keyCode, event);
    }

    @Override
    protected void onDestroy() {
        if (webView != null) {
            webView.destroy();
        }
        super.onDestroy();
    }
}
EOF

# BUILD LAGI
cd ~/WebViewBuilder
./gradlew clean assembleRelease
