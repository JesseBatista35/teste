O egress do simov-tqs funciona: chegou no binario.caixa:443. Então o egress no ceadecldlx021 está ok, e o bloqueio é específico para o destino 10.116.93.230:21153, ou seja, falta regra de firewall. O egress de DES é outro (10.116.221.66).

(De novo o <pod-backend-des> era marcador.) O pod de DES equivalente é o simov-imoveiscaixa-backend-des-334-djgpn:

bash
D=simov-imoveiscaixa-backend-des-334-djgpn
oc exec -n simov-des $D -- env | grep -E 'DB_SERVER|DB_CATALOG|DB_USER_ID'
oc exec -n simov-des $D -- curl -sv --connect-timeout 5 telnet://10.116.93.230:21153 </dev/null

Isso só serve para fechar a justificativa da regra:

DES usa o mesmo 10.116.93.230:21153 e conecta: existe regra só para 10.116.221.66, e falta a mesma para o egress de TQS.
DES usa outro servidor: o SQL Server de TQS nunca foi liberado para o OKD NPRD. Na prática é a mesma regra.

Nos dois casos, a solicitação é:

Origem 10.116.209.2 (egress do namespace simov-tqs, OKD4 NPRD) → Destino 10.116.93.230 TCP 21153

Abra pelo "Inclusão de Regras", com aprovação do Flávio/Reinaldo, vinculando a REQ do Matheus.

Depois que a regra for aplicada, valide com o mesmo curl telnet://10.116.93.230:21153 a partir do pod TQS e peça ao Matheus para testar o login de novo. Se o erro de "CORS" continuar com o banco já respondendo, aí o próximo passo é o SSO de DES sendo usado em TQS.
