Skip to main content
projetos
/
Caixa
/
Repos
/
Files
/

SIBDO-web-config
Search








SIBDO-web-config

httpd
00-mpm.conf
httpd.conf
vhost.conf
jboss
jboss-custom.cli
jboss-deployments
jboss-modules-custom
standalone-full-ha.xml
standalone.conf
README.md

master

/
Type to find a file or folder...
Files
failed

Clone

Contents
History

httpd
29 de out.
9a4d29e5
Deleted teste Rafael Ferreira Sampaio
jboss
22 de out.
f2247802
Alterar driver do postgresql Diego Luiz Diogenes Menezes
README.md
10 de nov. de 2023
1d39e649
Primeiro commit Rafael Augusto Soares
Exemplo de Repositório de Configuração para JBOSS (VM)
Esse repositório está organizado por pastas

Pastas Disponíveis
ansible
httpd
jboss
so
Para novos sistemas utilizar essa estrutura de pastas. Obs: A antiga estrutura ainda irá funcionar, mas futuramente será descontinuada

Template JBOSS EAP
Template de config utilizado com as aplicações Jboss em VM

Arquivos
/jboss/standalone-full-ha.xml (Obrigatório)
/jboss/standalone.conf (Obrigatório)
/jboss/jboss-deployments (Opcional)
/jboss/jboss-custom.cli (Opcional)
/jboss/jboss-modules-custom (Opcional)
/jboss/configuration/custom.sh (Opcional)
/httpd/httpd.conf (Opcional)
/httpd/vhost.conf (Opcional)
/httpd/00-mpm.conf (Opcional)
/httpd/00-proxy.conf (Opcional)
/so/etc/host-{{ ambiente }} (Opcional)
/ansible/groups_var/{{ grupo_variavel }} (Opcional)
/ansible/inventory/{{ grupo_inventário }} (Opcional)
/jboss/standalone-full-ha.xml
Arquivo responsável pelas configurações básicas do sistema com datasource, logs, system-properties, filas MQ, entre outros.

/jboss/standalone.conf
Arquivo responsável pelas configurações iniciais do JBOSS como memoria a ser utilizada, inicialização de bibliotecas, jks, configurações de proxy entre outras.

/jboss/jboss-deployments
Arquivo responsável por adicionar Deployments adicionais que não estão disponíveis por padrão nas imagens das VMs. Conforme descrito na WIKI

/jboss/jboss-custom.cli
Arquivo responsável por executar alguma configuração adcional via jboss-cli.

/jboss/jboss-modules-custom
Arquivo responsável por adicionar Módulos adicionais que não estão disponíveis por padrão nas imagens das VMs.

/jboss/configuration/custom.sh
Arquivo responsável por executar um script customizado em bash.

/httpd/httpd.conf
O arquivo "httpd.conf" é usado para definir as diretrizes que o Apache segue ao iniciar e executar, e também fornece aos administradores de sistemas a capacidade de personalizar o comportamento do Apache para atender às suas necessidades específicas. Algumas das configurações comuns incluem a porta que o Apache escuta, o local dos arquivos de log, a configuração de virtual hosts, entre outros.

/httpd/vhost.conf
O arquivo "vhost.conf" é responsável para customizar as configurações do apache.

/httpd/00-mpm.conf
O arquivo 00-mpm.conf é usado para configurar o MPM (Mod_Process_Management) do Apache. O MPM é responsável por gerenciar as solicitações HTTP para o servidor Apache e determinar como os processos serão gerenciados e escalados para atender a essas solicitações. O arquivo 00-mpm.conf permite que você configure o MPM do Apache para suas necessidades específicas.

/httpd/00-proxy.conf
Arquivo responsável para habilitar e desabilitar módulos especificos do proxy.

/so/etc/host-{{ ambiente }}
Arquivo responsável para acrescentar/modificar o arquivo de hosts do sistema operacional de acordo com o ambiente (des,tqs,hmp,prd).

/ansible/groups_var/{{ grupo_variavel }}
Arquivo responsável por alterar os grupos de variáveis para grupos específicos que contém variáveis que não se aplicam ao padrão da esteira.

/ansible/inventory/{{ grupo_inventário }}
Arquivo responsável por alterar os grupos de inventário para grupos específicos que contém invetários que não se aplicam ao padrão da esteira.

