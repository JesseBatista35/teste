Rainier, boa tarde! Ajustei aqui o sineb-des. Excluir pod não resolveria: os pods de deploy finalizados já não contam na quota, e os que estão rodando seriam recriados na hora. O que travou foi o limite de pods da quota (8 de 8). Os 4 pods shield-* que subiram há uns 8 dias ocuparam o espaço, e os deploys do backend e do frontend passaram a falhar com "unable to create deployer pod".

Aumentei a quota de pods para 16, mantendo CPU e memória como estavam. Agora é só rodar a release de novo que deve subir normalmente. Qualquer coisa, me chama!
