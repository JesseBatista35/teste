1 — Target do APK que foi para a Google Play

/opt/ferramentas/android-sdk/build-tools/36.0.0/aapt dump badging /opt/temp/Ecobranca/app-1.4.8.563820/Ecobranca-1.4.8-Hmp.563820.apk | grep -iE "targetSdk|sdkVersion|versionCode"

2 — O que está no código da branch

grep -nE "targetSdk|compileSdk|minSdk" /opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/r11/a/SIECO-Android/app/build.gradle

3 — Plataformas instaladas no SDK

ls /opt/ferramentas/android-sdk/platforms

Se o primeiro comando der erro de permissão ou de arquivo não encontrado, rode ls -l /opt/temp/Ecobranca/app-1.4.8.563820/ e me mande também.
