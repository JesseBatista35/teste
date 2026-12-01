<img width="963" height="846" alt="image" src="https://github.com/user-attachments/assets/68da2235-d44d-48ef-aed3-d9f0b615c6cd" />



ssh: connect to host 10.122.154.12 port 22: Connection timed out
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$ ssh 10.122.154.12
The authenticity of host '10.122.154.12 (10.122.154.12)' can't be established.
ED25519 key fingerprint is SHA256:JkaCAcZpG/lEACNFl2NY5O+6C3hj0MW4ltg4DvVaV0E.
This key is not known by any other names
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '10.122.154.12' (ED25519) to the list of known hosts.
***********************************************************************
(1) - Este e um computador privado de propriedade da Caixa Economica
Federal. Usuarios autorizados e nao autorizados nao possuem direitos de
divulgar as informacoes contidas aqui.
(2) - Ao fazer uso do sistema, o usuario esta ciente que pode estar
sendo monitorado, interceptado e auditado pelo departamento competente
da Caixa Economica Federal.
(3) - O uso nao autorizado ou improprio deste sistema pode resultar em
um processo disciplinar administrativo e/ou punicao atraves de acoes
civis ou criminais. Ao continuar o uso deste sistema, indica que voce
esta ciente e concordando com os termos e condicoes acima descritos.

Pressione <Control+D> IMEDIATAMENTE se voce nao concorda com as
condicoes deste aviso
***********************************************************************
p585600@10.122.154.12's password:
Creating home directory for p585600.
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ timeout 5 bash -c '</dev/tcp/10.122.154.12/80' && echo ABERTA || echo BLOQUEADA
ABERTA
-sh-4.2$
-sh-4.2$
-sh-4.2$ curl -m 10 -s -o /dev/null -w "%{http_code}\n" http://10.122.154.12/deploy/node_exporter
200
-sh-4.2$
-sh-4.2$
-sh-4.2$ exit
logout
Connection to 10.122.154.12 closed.
[p585600@cadsvitrlx100 ~]$ ssh 10.116.202.84
p585600@10.116.202.84's password:
Last login: Tue Dec  1 09:29:42 2026 from 10.122.150.31
[p585600@caddeapllx2898 ~]$
[p585600@caddeapllx2898 ~]$



cara eu achei a vm entrei no vcenter e liguei a palca de rede estava desligada>>


tesite e deu certo


rodamos a release e passou,


Skip to main content
projetos
/
Caixa
/
Pipelines
/
Releases
/
SIRTA-legado-esteira
/
SIRTA-legado-esteira-51
Search








SIRTA-legado-esteira

SIRTA-legado-esteira-51


EC DES

Succeeded


Pipeline

Tasks

Variables

Logs

Tests
Agent job
Started: 01/12/2026, 10:49:49
Pool:
Release-Linux
·
Agent: cadsvaprlx070.intra.caixa.gov.br

5m 50s

Initialize job
·
succeeded
1s

Pre-job: Download secure file
·
succeeded
1s

Pre-job: Download secure file
·
succeeded
1s

Download Artifacts
·
succeeded
1 warning
2s

Exportando as variáveis do arquivo Trust Store
·
succeeded
<1s

Recupera VEC
·
succeeded
2s

VEC - Aferição
·
succeeded
1 warning
<1s

Exportar variáveis NFS
·
succeeded
<1s

Exportar variáveis Infrafácil
·
succeeded
<1s

Alocando o IP (AlocaIP e Infradevops)
·
succeeded
25s

Exporta as variáveis para o Terraform
·
succeeded
1s

Replace tokens in **/*.tfvars.json **/*.tf
·
succeeded
<1s

Remove caracteres
·
succeeded
1s

Install Terraform 1.3.5
·
succeeded
<1s

Terraform init
·
succeeded
8s

Terraform validate
·
succeeded
1s

Terraform workspace
·
succeeded
1s

Terraform destroy
·
succeeded
<1s

Terraform apply
·
succeeded
18s

Definir size como executado
·
succeeded

17s

Cadastrar Servidor no Satellite
·
succeeded
53s

Valida Variáveis Obrigatórias
·
succeeded
<1s

Recuperando URL Pacote Nexus
·
succeeded
1s

Recupera Pacote
·
succeeded
1s

Recuperando nome do repositório
·
succeeded
1s

Convertendo Minúsculo e Definindo nome do Projeto/Repositório
·
succeeded
1s

Corrigindo Codificação Arquivos dos2unix
·
succeeded
<1s

Alterando Valores placeholders nos arquivos de config
·
succeeded
<1s

Valida XML JBOSS
·
succeeded
1s

Git clone https://devops.caixa/projetos/Infraestrutura/_git/esteira-logs
·
succeeded
1s

Cria Streams Graylog
·
succeeded
2s

Permissionamento LDAP
·
succeeded
18s

Configurando JBoss
·
succeeded
5s

Configurando Stack de Monitoração
·
succeeded
44s

Configurando Logrotate
·
succeeded
9s

Configurando o Apache
·
succeeded
27s

Deploy Secure Files [JBOSS]
·
succeeded
7s

Deploy Config no JBOSS
·
succeeded
53s

Deploy Pacote no JBOSS
·
succeeded
9s

Check Deployments [JBOSS]
·
succeeded
12s

Atualizando versão no PortalIF
·
succeeded
1s

Resumo da release
·
succeeded
1s

Finalize Job
·
succeeded
<1s
View detailed logs
Cannot edit in read-only editor
Showing 6870 items.

Collapsed

Expanded

Collapsed

Row 27

Row 2

Showing filters 1 through 2

Row 2

Showing 26 deployments

Row 2

Showing 26 deployments

Row 2

Row 3

Row 2




me jauda com uma menssegem para enviar na sala..

pessao lse chegar alguma demadna 


com erro no step configurando stack de monitoração.. so rrodar a relsese novamente problema resolvido

