Passo 1 — Confirmar o target do APK atual
No agente agent-mobile-linux-proxy-novo, rode:

aapt2 dump badging /opt/temp/Ecobranca/app-1.4.8.563820/Ecobranca-1.4.8-Hmp.563820.apk | grep -i targetSdk

Se aparecer targetSdkVersion:'35' (ou menor), está confirmado: o problema está no código do app.

Passo 2 — Ver se o agente já tem o SDK 36
No mesmo agente:

sdkmanager --list_installed | grep -E "platforms;android-36|build-tools;36"
Se aparecer: a esteira já está pronta e o ajuste é só do dev.
Se não aparecer: essa parte é sua. Instale platforms;android-36 e build-tools;36.0.0, ou peça para quem administra o agente.

Passo 3 — Devolver para o dev o que ele precisa mudar
No build.gradle do app:

compileSdk = 36 e targetSdk = 36
Android Gradle Plugin 8.10 ou mais recente (com Gradle 8.11.1 ou mais recente)

Depois disso ele gera uma nova versão e você roda a release de novo no HMP.

Passo 4 — Desligar o debug da release
Na release do SIECO-Android, mude a variável system.debug de true para false.

Passo 5 — Avisar sobre a chave exposta
O log do chamado mostra a chave privada da conta de serviço do Google Play. Avise quem administra essa conta (o dono do app na Play Console ou o time de segurança) para gerar uma chave nova e apagar a antiga. Depois, atualize o secure file da esteira com o JSON novo.

Comece pelos passos 1 e 2 e me mande o resultado. A partir dele eu te digo o próximo passo.
