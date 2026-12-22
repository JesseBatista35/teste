Prezados(as),

Encaminhamos esta WO à equipe de Infraestrutura, pois o impedimento atual depende de atuação em servidor e VM, fora do escopo da Esteira DevOps NPRD.

O que foi feito pela esteira
O erro informado na abertura ocorria porque o template eap71-jdk8-apache24-rhel79-v012_CLONE não existe mais no ambiente. No SIFES-internet (DES e TQS), a variável foi ajustada para a versão v019. Em DES, a etapa Terraform apply foi concluída com sucesso em 22/12/2026.

Impedimento atual

O servidor 10.122.154.12 (CBRSVAPRLX017) não responde. A esteira baixa dele a configuração de LDAP durante a criação das VMs:
http://10.122.154.12/repos/rhel7/openldap/nslcd.conf
Houve timeout em 18/12/2026, a partir da VM, e em 22/12/2026, às 16:40, a partir de estação de trabalho.
A VM CADDEAPLLX981 (10.116.194.209), do SIFES-internet DES, está ligada e responde por SSH, mas recusa o login da esteira ("Invalid/incorrect username/password"), o que impede o deploy. A suspeita é que ela tenha sido criada sem a configuração de LDAP.

Solicitamos

Informar se o servidor 10.122.154.12 voltará a operar ou qual servidor deve ser usado no lugar dele;
Verificar na VM CADDEAPLLX981 o arquivo /etc/nslcd.conf, o serviço nslcd e o motivo das recusas de login em /var/log/secure (22/12/2026, por volta das 16:29);
Corrigir o acesso à VM ou orientar sobre a sua recriação.

Os demais módulos do SIFES ainda precisam da revisão do template e serão tratados pela esteira após a liberação deste impedimento, pois podem ser afetados pela mesma indisponibilidade.

Após a correção, favor devolver a WO à Esteira DevOps NPRD para nova release e validação.

Atenciosamente,
Jessé Batista
Esteira DevOps NPRD
