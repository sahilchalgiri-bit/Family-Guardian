# Family-Guardian
Free Family Safety Android App

name: Build Family Guardian APK

on:
  workflow_dispatch:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Setup Android SDK
        uses: android-actions/setup-android@v3

      - name: Install Android SDK
        run: sdkmanager "platforms;android-35" "build-tools;35.0.0"

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Create Android project
        run: |
          mkdir -p app/src/main/java/com/familyguardian/app

          cat > settings.gradle <<'EOF'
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
          rootProject.name = "FamilyGuardian"
          include ':app'
          EOF

          cat > build.gradle <<'EOF'
          plugins {
              id 'com.android.application' version '8.7.3' apply false
          }
          EOF

          cat > app/build.gradle <<'EOF'
          plugins {
              id 'com.android.application'
          }

          android {
              namespace 'com.familyguardian.app'
              compileSdk 35

              defaultConfig {
                  applicationId 'com.familyguardian.app'
                  minSdk 23
                  targetSdk 35
                  versionCode 1
                  versionName '1.0'
              }
          }
          EOF

          cat > app/src/main/AndroidManifest.xml <<'EOF'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <application
                  android:theme="@android:style/Theme.Material.Light.NoActionBar"
                  android:label="Family Guardian"
                  android:allowBackup="false">
                  <activity
                      android:name=".MainActivity"
                      android:exported="true">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN"/>
                          <category android:name="android.intent.category.LAUNCHER"/>
                      </intent-filter>
                  </activity>
              </application>
          </manifest>
          EOF

          cat > app/src/main/java/com/familyguardian/app/MainActivity.java <<'EOF'
          package com.familyguardian.app;

          import android.app.Activity;
          import android.os.Bundle;
          import android.graphics.Color;
          import android.view.Gravity;
          import android.widget.LinearLayout;
          import android.widget.TextView;

          public class MainActivity extends Activity {
              @Override
              public void onCreate(Bundle state) {
                  super.onCreate(state);

                  LinearLayout layout = new LinearLayout(this);
                  layout.setOrientation(LinearLayout.VERTICAL);
                  layout.setPadding(28, 40, 28, 28);
                  layout.setBackgroundColor(Color.rgb(245, 248, 255));

                  TextView title = new TextView(this);
                  title.setText("Family Guardian");
                  title.setTextSize(30);
                  title.setTextColor(Color.rgb(25, 55, 100));
                  title.setGravity(Gravity.CENTER);
                  layout.addView(title);

                  TextView subtitle = new TextView(this);
                  subtitle.setText("\nYour Family Safety Dashboard");
                  subtitle.setTextSize(19);
                  subtitle.setTextColor(Color.DKGRAY);
                  layout.addView(subtitle);

                  TextView info = new TextView(this);
                  info.setText(
                      "\nWelcome!\n\n" +
                      "Family Safety: Getting Started\n\n" +
                      "Screen Time: Not connected\n\n" +
                      "App Usage: Not connected\n\n" +
                      "Location Sharing: Not connected\n\n" +
                      "Safety Alerts: Not connected\n\n" +
                      "Connect family devices with their knowledge and consent."
                  );
                  info.setTextSize(17);
                  info.setTextColor(Color.DKGRAY);
                  layout.addView(info);

                  setContentView(layout);
              }
          }
          EOF

      - name: Build APK
        run: gradle assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: Family-Guardian-APK
          path: app/build/outputs/apk/debug/app-debug.apk
