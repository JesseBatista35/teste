A release da siifx-caixinhas-api-aplicacao em DES (namespace siifx-des, OKD4 NPRD) foi executada com sucesso e a aplicação está no ar.

Causa identificada:
Os pods do namespace siifx-des não conseguiam obter os segredos no BeyondTrust (sicsn.caixa). A autenticação era recusada por regra de IP de origem (Failed to authenticate due to one or more authentication rules). O tráfego do namespace estava saindo com o IP do nó de egress (10.116.208.57) em vez do egress IP do projeto (10.116.220.69).

Ação realizada:
Junto com a Segurança (Lucas Vinicius), o IP 10.116.208.57 foi liberado temporariamente na regra da API do BeyondTrust. Com isso, os segredos voltaram a ser entregues e o deploy foi concluído.

Correção definitiva:
O ajuste do egress IP é no namespace siifx-des, comum às duas aplicações. Ele já foi encaminhado ao time de Infraestrutura do cluster OKD4 na demanda da siifx-api-aplicacao (REQ000147450022). A correção feita lá vai atender também esta aplicação, sem ação adicional nesta REQ.

Vinculado ao INC00303787.
