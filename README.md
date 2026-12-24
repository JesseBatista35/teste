Sim, pode pedir. O servidor não chega no Blob em nenhuma porta, e sem esse acesso a release não passa.

Campo	Valor
Origem	10.116.196.235 (caddeapllx1501, DES)
Destino	10.244.61.74 (stgsiopivendasonline.blob.core.windows.net)
Portas	TCP 2049 e 111
Motivo	Montagem NFS v3 de /arquivos-recebidos no deploy do SIOPI-Web

Em paralelo, pergunte à Nuvem se o private endpoint 10.244.61.74 está ativo. Se ele estiver fora, a regra sozinha não resolve, e o teste que fizemos não diferencia uma coisa da outra.

Quando a regra for aplicada, teste a 2049 e a 111 de novo antes de rodar a release.

o que colcoar na justificativa

Pode colar assim:

Liberação necessária para que o servidor caddeapllx1501 (10.116.196.235), do SIOPI-Web em DES, acesse via NFS v3 o Azure Blob Storage stgsiopivendasonline.blob.core.windows.net (private endpoint 10.244.61.74), nas portas TCP 2049 e 111.

O deploy da aplicação monta esse storage no diretório /arquivos-recebidos. Sem o acesso, a montagem falha com "Connection timed out" e a release é interrompida, impedindo a publicação do SIOPI-Web em DES. Em teste feito a partir do servidor em 24/12/2026, o DNS resolveu corretamente para 10.244.61.74, mas não houve conexão nas portas 2049 e 111.

Acesso restrito ao ambiente de Desenvolvimento, com origem e destino únicos. Demanda relacionada: WO0000082737791.

Se o campo tiver limite de caracteres, use a versão curta:

Permitir que o caddeapllx1501 (10.116.196.235), SIOPI-Web DES, monte via NFS v3 o Azure Blob stgsiopivendasonline (10.244.61.74), portas TCP 2049 e 111. Sem o acesso, o deploy falha com "Connection timed out" e a aplicação não é publicada. WO0000082737791.
