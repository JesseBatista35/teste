Boa tarde, Débora!

Isso, esse caminho é a pasta do SIACB. Essa é a configuração que está hoje no DES do sitch-jsf-backend: o volume montado em /sistemas/SITCH aponta para ela. Foi criado assim há quase 3 anos, provavelmente reaproveitando o caminho de outro sistema na época. No TQS já está correto, numa pasta própria do SITCH (SITCH_TQS_FGW).

Mesmo sendo a pasta do SIACB, é por ela que os arquivos do SICCP chegam hoje no DES. Lá dentro tem arquivos DES.CCP...ICCP21H0 e TCH_MZ..., o último de jan/2025.

Por isso a ideia é usar o novo compartilhamento /fs_sitch para tirar o SITCH dessa pasta emprestada, mantendo o mesmo caminho na aplicação (/sistemas/SITCH). Só preciso que o desenvolvedor confirme se é isso mesmo, a substituição, e se precisa copiar os arquivos que estão lá hoje.

Um ponto de atenção: depois da troca, o SICCP (mainframe) vai ter que gravar no novo compartilhamento, e não mais na pasta do SIACB. A liberação dos IPs do mainframe no novo NFS ainda não aparece na WO.
 
