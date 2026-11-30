Para confirmar, verifique:

bash
# qual imagem/versão o RC 451 usa
oc get rc sidcx-backend-quarkus-des-451 -n sidcx-des -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'

# log do pod 451 (deve mostrar o mesmo ORA-17002)
oc logs sidcx-backend-quarkus-des-451-dnxss -n sidcx-des | grep -E "ORA-|health|started in" | head -20

# teste de porta de dentro dele
oc rsh -n sidcx-des sidcx-backend-quarkus-des-451-dnxss \
  bash -c 'for ip in 10.116.101.25 10.116.101.26 10.116.101.27; do timeout 5 bash -c "</dev/tcp/$ip/1521" && echo "$ip OK" || echo "$ip FALHOU"; done'

Se o 451 mostrar o ORA-17002 e o teste de porta falhar ou travar, dá para levar para a DBA ou para Redes. O resumo seria: "sem conexão do namespace sidcx-des (OKD4 NPRD) para cnpexdadvm01-scan8:1521 / ORAD01BC desde algum momento entre 16/11 à tarde e 18/11 de manhã".
