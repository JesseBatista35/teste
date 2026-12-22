Prezados(as),

Informamos que a demanda segue em tratamento pela equipe da Esteira DevOps NPRD.

O erro informado na abertura ocorre porque o template de VM configurado nas esteiras do SIFES (eap71-jdk8-apache24-rhel79-v012_CLONE) não existe mais no ambiente. No SIFES-internet, o template foi substituído pela versão v019, que foi localizada corretamente.

Após esse ajuste, foram identificados outros impedimentos, distintos do erro original:

Falta de resposta do servidor de repositório utilizado na configuração da VM, o que manteve a release anterior em execução por tempo prolongado, até ser cancelada;
Instabilidade na consulta de credenciais ao cofre BeyondTrust, com sucesso após novas tentativas automáticas.

Neste momento, a release SIFES-1633 (SIFES-internet, DES) está em execução, na etapa Terraform apply. Os demais módulos serão tratados após a validação deste primeiro, para evitar impacto nos ambientes.

Como a solução envolve vários módulos e depende também de componentes de infraestrutura, será necessário prazo adicional para a conclusão. Novas atualizações serão registradas nesta WO.

Atenciosamente,
Jessé Batista
Esteira DevOps NPRD
