SIGSJ — Correção da geração de PDF (erro de fonte)

A partir do log que a Gisele enviou, identificamos a causa das falhas na geração de PDF:

JRFontNotFoundException: Font 'Lucida Sans' is not available to the JVM

Causa: os relatórios (JasperReports) usam a fonte "Lucida Sans". O ambiente legado rodava Oracle JDK 1.6, que trazia as fontes Lucida embutidas no JRE — por isso funcionava. A VM nova roda OpenJDK, que não traz essas fontes, então o Jasper quebrava. No ambiente local do dev funciona porque é Windows e tem a fonte instalada.

Correção aplicada: copiei as fontes Lucida do legado para a VM e reiniciei o JBoss. O fc-list já reconhece a "Lucida Sans".

Já aplicado em: SIGSJ-intranet (caddeapllx955). ✅

Gisele, quando puder, testa a geração de PDF no intranet (ex: a tela Consulta/Alteração que estava quebrando). Assim que você validar, eu replico a correção nos demais módulos (boleto e internet).

Obs.: a fonte é do SO, então a esteira de config não persiste isso. A médio prazo, o ideal é o dev empacotar um font-extension do Jasper (com os .ttf) no WAR, pra a aplicação não depender da fonte do servidor.
