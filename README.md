Prezados,

O erro informado na abertura, na etapa "Deploy Config no JBOSS" do SIOPI-Web em DES, foi analisado. A falha era de autenticação na API do storage Isilon (401 Unauthorized) e não ocorre mais: em nova execução em 24/12/2026, o volume /opt/sistemas foi montado com sucesso no servidor caddeapllx1501.

Na mesma execução, a release avançou e foi interrompida em outro ponto: a montagem do Azure Blob stgsiopivendasonline em /arquivos-recebidos, feita pelo custom.sh da aplicação. O servidor (10.116.196.235) não consegue conexão com o endpoint do storage (10.244.61.74).

Para tratar esse ponto, foi solicitada a regra de firewall ID 99897, com liberação das portas TCP 2049 e 111. A regra está pendente de aprovação e aplicação pela equipe responsável.

Após a aplicação da regra, a release deverá ser executada novamente com VERSION_APP = hisocial9.0019, ou versão mais recente indicada pelo desenvolvimento. Caso a falha persista, solicitamos a abertura de nova demanda, com o log da execução e referência à regra 99897.

Atenciosamente,
Jessé Batista
Esteira DevOps NPRD
