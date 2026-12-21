Assunto: Egress IP do namespace siifx-des não aplicado (saída com o IP do nó) – OKD4 NPRD – INC00303787

Ambiente: OKD4 NPRD (DES)
Namespace: siifx-des
Aplicações afetadas: siifx-api-aplicacao-des (e provavelmente siifx-caixinhas-api-aplicacao-des, que está no mesmo namespace)
Incidente relacionado: INC00303787 – SIIFX (urgência por causa da nova lei de IR em LCI/LCA e das Caixinhas)

Problema:
O init container do BeyondTrust (sicsn.caixa) estava falhando com Failed to authenticate due to one or more authentication rules. A regra do BeyondTrust valida o IP de origem, e a requisição chegava com o IP 10.116.208.57, em vez do egress IP do projeto.

Evidências:

oc get netnamespace siifx-des: egress IP configurado 10.116.220.69
oc get hostsubnet: o egress 10.116.220.69 está atribuído ao nó ceadecldlx037.nprd.caixa (HOST IP 10.116.208.57)
O pod estava no nó ceadecldlx038 (10.116.208.58). O tráfego é encaminhado para o nó de egress 037, mas sai com o IP do próprio nó (10.116.208.57) e não com o 10.116.220.69. Ou seja, o SNAT para o egress IP não está sendo aplicado.
A Segurança (Lucas Vinicius) confirmou no BeyondTrust a chegada pelo IP 10.116.208.57.

Contorno aplicado:
A Segurança liberou temporariamente o IP 10.116.208.57 na regra da API do BeyondTrust. Com isso, os segredos voltaram a ser entregues ao pod.

Solicitação:

Verificar se o egress IP 10.116.220.69 está de fato configurado na interface do nó ceadecldlx037.nprd.caixa.
Corrigir a aplicação do egress IP, ou movê-lo para outro nó saudável, para que o tráfego do siifx-des volte a sair pelo 10.116.220.69.
Verificar os demais egress IPs atribuídos ao mesmo nó, que podem ter o mesmo problema: 10.116.220.91, 10.116.220.161, 10.116.209.131, 10.116.221.246, 10.116.220.94, 10.116.220.54, 10.116.220.217, 10.116.221.93, 10.116.220.93.

Depois da correção, a Segurança poderá remover o IP 10.116.208.57 da regra do BeyondTrust.

Contato: Jessé Batista (P585600) – Esteiras DES/TQS NPRD
