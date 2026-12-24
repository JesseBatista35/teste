Rodrigo, identifiquei a causa e já ajustei: a rota do SIPAR no OKD DES estava com uma configuração que não solicitava o certificado e ainda retornava erro 400. Agora o endereço https://sipar-inter-frontend-des.apps.nprd.caixa já solicita o certificado.

Pode testar em janela anônima, em Parcelamento CNS > Solicitar Parcelamento, e me dizer se o certificado é solicitado e se a tela abre? Se der erro, me manda a URL completa e o print, por favor.

Se ele disser que não funcionou:
