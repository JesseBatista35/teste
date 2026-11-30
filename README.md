Assunto: siiga-frontend-mfe-gestao-canais: indisponibilidade em DES após REQ000147165037 (AKS aks-pla-nprd)

Prezados,

Após o atendimento da REQ000147165037, a aplicação siiga-frontend-mfe-gestao-canais está indisponível em DES. A URL siiga-frontend-gestao-canais.des.caixa retorna 404 ou ERR_CONNECTION_RESET. TQS continua operante. O pipeline (CI/CD Workflow Generic, run 45892920403) conclui com sucesso.

Diagnóstico até aqui:

Pod saudável: o pod siiga-frontend-mfe-gestao-canais-des-58558855c9-klg4f está em execução. O nginx sobe sem erros e os probes do kubelet em / retornam 200 com o conteúdo esperado.
Nenhum tráfego de usuário chega ao pod: o log do pod registra apenas os probes, nenhum acesso externo. O 404 ou reset é gerado antes do pod, na camada de ingress/roteamento.
DNS e LB OK: os hosts .des.caixa e .tqs.caixa resolvem para o mesmo IP, 10.245.112.6, que é o LB interno kubernetes-internal (RG rg-managed-aks-pla-brazilsouth-nprd) do AKS aks-pla-nprd (rg-pla-nprd, assinatura Plataforma Adimplência - NPRD). Como TQS funciona pelo mesmo LB, DNS e rede até o cluster estão descartados.
Istio no cluster: o add-on de Istio está habilitado e não há AGIC. A entrada 10.245.112.6 deve corresponder ao ingress gateway do Istio (aks-istio-ingress).
Possível divergência de nome: o host com "mfe" (siiga-frontend-mfe-gestao-canais.des.caixa) não existe no DNS. Vale confirmar se o Gateway/VirtualService de DES ficou com o host correto (sem "mfe").
Sem acesso ao cluster pela esteira:
o cluster é privado e o az aks command invoke falha (Unschedulable: 9 nós com taints não tolerados);
o login via CLI é bloqueado por Acesso Condicional (530033);
o workspace law-pla-nprd (Container Insights) não contém tabelas de container (KubePodInventory/ContainerLogV2), apenas Heartbeat e MDCDetectionDNSEvents.

Solicitação: pedimos verificar no aks-pla-nprd:

o Gateway e o VirtualService de gestao-canais em DES comparados com TQS (hosts, gateways, TLS/credentialName, destino do Service);
se o Service de DES possui endpoints apontando para o pod;
os logs do ingress gateway do Istio atrás do 10.245.112.6 filtrando pelo host de DES;
o que a REQ000147165037 alterou no lado de DES.

Fico à disposição para apoiar.

Jessé Batista, CTIS/CESTI, Esteiras DevOps DES/TQS
