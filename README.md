O ponto importante: os três apps do namespace usam o mesmo banco (cnpexdadvm01-scan8:1521/ORAD01BC, usuário SDCXDS01). O backend-quarkus, o transferegov (api/backend) e o remanejamento. Isso dá o teste decisivo:

bash
oc get pods -n sidcx-des -o wide

# troque pelo nome do pod do transferegov-backend e do remanejamento
oc logs <pod-transferegov-backend> -n sidcx-des | grep -E "ORA-|health|started in" | tail -10
oc logs <pod-remanejamento> -n sidcx-des | grep -E "ORA-|health|started in" | tail -10

Na tela de DCs aparecia "1 of 1 pods", mas isso é a contagem, não o Ready. Olhe a coluna READY do get pods.

Como interpretar:

Os outros também estão 0/1 ou com ORA-17002: o problema é o banco ou o caminho até ele, para o namespace inteiro. Leve para a DBA (listener.log do SCAN) e para Redes.
Os outros estão 1/1 e conectando: mesmo namespace, mesmo egress, mesmo banco e mesmo usuário, mas só o backend-quarkus falha. Então a diferença está na imagem. O principal suspeito é o driver: esse pod usa o ojdbc 23.5.0.24.07 (vem com o Quarkus 3.14.1). Compare:
bash
oc exec <pod-transferegov-backend> -n sidcx-des -- sh -c 'ls /deployments/lib/main | grep -iE "ojdbc|quarkus-core"'
oc exec sidcx-backend-quarkus-des-451-dnxss -n sidcx-des -- sh -c 'ls /deployments/lib/main | grep -iE "ojdbc|quarkus-core"'

Se o ojdbc ou o Quarkus forem diferentes, vale ver se o dev subiu a versão do Quarkus/ojdbc entre a 2.0.0.008 (16/11) e as builds de 18/11.

Fora do escopo de hoje, mas vale corrigir: o grupo SIDCX-backend-tqs tem uma inconsistência.

O usuário é SDCXTS01, mas o _SECRET.QUARKUS_DATASOURCE_PASSWORD aponta para '${SDCXDS01_ORACLE}', que é a senha do usuário de DES.
Existe também um _ENV.QUARKUS_DATASOURCE_PASSWORD em texto no mesmo grupo.
O TQS aponta para o mesmo ORAD01BC do DES.

Quando a release chegar em TQS, isso provavelmente vai dar ORA-01017.
