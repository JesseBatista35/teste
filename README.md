2. Log da criação (o mais importante): nas releases SIFES-1628 a 1632, abra o Terraform apply e procure Creation complete. Nessa release, veja o que aparece depois de:

http://10.122.154.12/repos/rhel7/openldap/nslcd.conf
Tempo esgotado ou Desistindo, e mesmo assim Creation complete: a VM nasceu sem o LDAP. Causa confirmada.
200 OK e arquivo salvo: o LDAP foi baixado, e o foco passa a ser a credencial.
Quem pode verificar por dentro

O cadastro mostra CEPTISP, que parece ser a unidade responsável. Peça a eles, ou à INFRA, para olhar pelo console do vCenter:

Olá! Preciso de apoio com a VM CADDEAPLLX981 (10.116.194.209), do SIFES-internet DES, criada pela esteira. O SSH responde, mas recusa tanto o usuário da esteira quanto a minha matrícula, e por isso o deploy não avança.

Conseguem verificar pelo console, por favor:

se o arquivo /etc/nslcd.conf existe e está preenchido;
se o serviço nslcd está ativo;
o motivo das recusas em /var/log/secure, por volta das 16:29 de hoje.

A suspeita é que a configuração de LDAP não tenha sido aplicada na criação da VM. Obrigado!

Se a VM estiver mesmo sem LDAP, o caminho provável é recriá-la, mas só depois que a CESTI36 indicar o repositório substituto.

Comece pelo log da criação, que você consegue ver agora, e me mande o trecho a partir do nslcd.conf.
