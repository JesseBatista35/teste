Entendi, obrigado! Então a pasta SITCH_TQS_FGW é a da interface com o SIB2B/SINAF, e hoje ela está montada no TQS em /sistemas/SITCH.

No DES, esse mesmo /sistemas/SITCH aponta para a pasta do SIACB, onde estão chegando os arquivos do SICCP.

Pelo que entendi, o SITCH precisa dos dois fluxos:
- receber os cheques devolvidos do SICCP: novo compartilhamento /fs_sitch, montado em /sitch, como pedido na WO;
- gravar o arquivo para o SINAF: pasta do SIB2B, em /sistemas/SITCH.

Pode confirmar com o desenvolvedor:
1. Se a aplicação vai ler os arquivos do SICCP em /sitch (o novo ponto de montagem) e gravar o arquivo do SINAF em /sistemas/SITCH.
2. Se, no DES, o /sistemas/SITCH deve continuar na pasta do SIACB ou passar para a pasta do SIB2B de DES (se existir uma, qual é o caminho).
