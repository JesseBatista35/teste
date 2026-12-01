
-sh-4.2$
-sh-4.2$
-sh-4.2$ /opt/ferramentas/android-sdk/build-tools/36.0.0/aapt dump badging /opt/temp/Ecobranca/app-1.4.8.563820/Ecobranca-1.4.8-Hmp.563820.apk | grep -iE "targetSdk|sdkVersion|versionCode"
package: name='br.gov.caixa.ecobrancamobile' versionCode='271563824' versionName='1.4.8' platformBuildVersionName='15' platformBuildVersionCode='35' compileSdkVersion='35' compileSdkVersionCodename='15'
sdkVersion:'23'
targetSdkVersion:'35'
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ grep -nE "targetSdk|compileSdk|minSdk" /opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/r11/a/SIECO-Android/app/build.gradle
14:    compileSdk 35
34:        minSdk 23
36:        targetSdk 35
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ ls /opt/ferramentas/android-sdk/platforms
android-26  android-27  android-28  android-29  android-30  android-31  android-32  android-33  android-34  android-35  android-36  android-37.0
-sh-4.2$
