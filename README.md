Olá! Estou com a WO0000082711530, da instalação do certificado siacc.apipix.des.caixa.gov.br para o mTLS com a fila MQ em DES.

Encontrei duas releases: SIACC-api-pix e SIACC-api-pix-okd4. Na primeira, o EC DES da 1.3.9.30(2) falhou em 03/12 no login do OpenShift. Para eu instalar no lugar certo, pode me confirmar:

Qual das duas está em uso hoje em DES? A outra pode ser desconsiderada?
A aplicação já está preparada para ler o certificado? Se sim, qual o caminho, o formato (.p12 ou .jks) e o nome das variáveis de keystore, truststore e senha?
Quais os dados do MQ em DES: host, porta, queue manager, canal e cipher?
O time do MQ já liberou esse certificado no canal?
