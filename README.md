O que verificar

No CNS, abra o F12 → Network, marque Preserve log, clique em Solicitar Parcelamento e anote a URL e o status. Use janela anônima, porque o navegador guarda a escolha do certificado e pode não mostrar o pop-up de novo.
Veja se esse host pede certificado:
bash
openssl s_client -connect HOST:443 -servername HOST </dev/null 2>/dev/null | grep -iA5 "client certificate"

No client certificate CA names sent indica que provavelmente não pede.

Se for OKD, veja o tipo da rota:
bash
oc get route -n sipar-des -o custom-columns=NAME:.metadata.name,HOST:.spec.host,TLS:.spec.tls.termination
edge: o caminho costuma ser passthrough, com o Apache do pod fazendo o TLS e exigindo o certificado, ou um Apache na frente, como no SICRF.
passthrough: confira SSLVerifyClient e SSLCACertificateFile no Apache do pod.

Para mandar no chat agora:

Rodrigo, só para confirmar: o CNS e o Regularidade FGTS (SICRF) estão pedindo o certificado normalmente, e o problema é só no Parcelamento CNS > Solicitar Parcelamento (SIPAR), certo? Me manda, por favor, a URL que abre depois do clique e um print da tela ou do erro. A release 397 que você mandou é a do SIPAR? Vou verificar se esse endereço está configurado para exigir o certificado.

A conversa do Marcio com a Andrea sobre o gerirdemandas.conectividade.caixa.gov.br parece ser outro assunto: ela só respondeu que não tiraram do ar. Eu não misturaria com o SIPAR.

Me manda a URL do passo 1 e a saída dos comandos, e eu te digo o ajuste exato.
