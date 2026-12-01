Prezados(as),

Analisamos a falha no stage HMP da release SIECO-Android-ORIGINAL (release 563820) e verificamos que a esteira não precisa de ajustes.

Causa: o APK gerado (Ecobranca-1.4.8-Hmp.563820.apk) está com targetSdkVersion 35 e compileSdkVersion 35. Isso foi confirmado na análise do próprio artefato e no arquivo app/build.gradle da branch features/1.4.8-SDK36+hibrido+24973845_CONSULTAR_GRUPO_PAGADORES_MERGED (commit 77a81e62). Desde 31/10/2026, a Google Play exige o nível 36 da API (Android 16) para atualizações de apps, por isso o commit na loja foi recusado. O agente de build já tem a plataforma Android 36 e o build-tools 36.0.0 instalados.

Ação necessária (equipe de desenvolvimento): no arquivo app/build.gradle, alterar para compileSdk 36 e targetSdk 36. Se necessário, atualizar também o Android Gradle Plugin para a versão 8.10 ou superior. Em seguida, gerar uma nova release. Essa correção vale para os stages HMP e PRD.

Ponto de atenção (segurança): a release estava com system.debug = true. Com isso, o log anexado a esta demanda expôs a chave privada da conta de serviço usada para publicar na Google Play. O debug já foi desativado na release. Recomendamos que os responsáveis pela conta na Google Play Console gerem uma nova chave e revoguem a atual, e que o log anexado seja removido do chamado. Após a geração da nova chave, solicitamos que nos encaminhem o novo arquivo para atualização na esteira.

Encerramos a demanda por não haver ajuste a ser feito na esteira.

Atenciosamente,
Jessé Batista – CESTI
