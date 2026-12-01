Passo 1 — Achar o aapt e ler o target do APK

find / -name "aapt*" -path "*build-tools*" 2>/dev/null

Pegue qualquer caminho da lista (pode ser o aapt ou o aapt2) e rode:

<caminho>/aapt dump badging /opt/temp/Ecobranca/app-1.4.8.563820/Ecobranca-1.4.8-Hmp.563820.apk | grep -iE "targetSdk|sdkVersion"

Passo 2 — Ver o que está no código da branch

grep -nE "targetSdk|compileSdk|minSdk" /opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/r11/a/SIECO-Android/app/build.gradle
grep -n "com.android.tools.build\|com.android.application" /opt/ferramentas/agent-tfs/agent-mobile-linux-proxy-novo/work_ads/r11/a/SIECO-Android/build.gradle

Passo 3 — Ver quais SDKs o agente tem
Na lista do passo 1 aparece o caminho do SDK (a pasta acima de build-tools). Use esse caminho:

ls <pasta_do_sdk>/platforms
ls <pasta_do_sdk>/build-tools

Me mande as três saídas. Como interpretar:

Código com 36 e APK com 35 ou menos: o problema está na esteira. Ou o build não usou o código certo, ou o "Download App - Nexus" baixou um APK antigo. Aí a correção é sua.
Código com 35 ou menos: a correção é do dev.
android-36 ausente em platforms: o agente precisa ser atualizado.

O log também confirmou SYSTEM_DEBUG = true na release, que é o passo 4 da lista anterior. Pode desligar quando quiser.
