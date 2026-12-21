1. Confirmar pela mensagem exata

bash
oc get rc sigpd-frontend-tqs-86 -n sigpd-tqs -o jsonpath='{.status.conditions[*].message}{"\n"}'

Deve vir algo como minimum cpu usage per Container is 200m, but request is 30m.

2. Corrigir na origem

Procure o 30m nas variáveis da release SIGPD-frontend-okd4 (escopo EC TQS), nos grupos da Library vinculados e no template angular-caixa-release. Troque para 200m. Se ajustar só no cluster, a próxima release pode voltar com o valor antigo.

3. Destravar e subir

Cancele o rollout atual, que não vai concluir com esse valor:

bash
oc rollout cancel dc/sigpd-frontend-tqs -n sigpd-tqs

Depois reexecute o stage EC TQS. A RC-78 continua atendendo.

Se quiser validar antes direto no cluster, rode após o cancel:

bash
oc set resources dc/sigpd-frontend-tqs -n sigpd-tqs -c sigpd-frontend-tqs \
  --requests=cpu=200m,memory=512Mi --limits=cpu=500m,memory=1Gi
oc get rc -n sigpd-tqs | grep sigpd-frontend-tqs

Se não aparecer uma RC nova, rode oc rollout latest dc/sigpd-frontend-tqs -n sigpd-tqs.

4. Ver o que mudou desde a RC-78

bash
oc get rc sigpd-frontend-tqs-78 -n sigpd-tqs -o jsonpath='{.spec.template.spec.containers[*].resources}{"\n"}'

Se a 78 tiver 200m ou mais, o 30m entrou depois, na configuração da release. Se também tiver 30m, o provável é que o LimitRange tenha mudado após 18/12, quando o pod atual foi criado.

Outro ponto para confirmar com o dev: em TQS, o KEYCLOAK_SSO_API está como https://login.des.caixa/auth. Não impede o pod de subir, mas, se não for intencional, o login vai usar o SSO de DES.

Me manda a saída dos passos 1 e 4. Se você não achar de onde vem o 30m, manda também o log da task "Criando nova APP".
