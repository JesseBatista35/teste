

-sh-4.2$
-sh-4.2$ cd /logs/jboss-eap/hc/servers
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ grep -c "CI099" */server.log* 2>/dev/null | grep -v ":0$"
sifec-intranet5_lx0067/server.log:2
sifec-intranet5_lx0067/server.log.1:8
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ grep -A10 "pesquisa-cadastral/v1/pesquisar" */server.log* | grep -E "1 < [0-9]{3}$" | sort | uniq -c
      8 sifec-intranet5_lx0067/server.log.1-1 < 500
      2 sifec-intranet5_lx0067/server.log-1 < 500
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ grep -h "CI099" */server.log* | head -1
{"integracao":{"codigo":"CI099","mensagem":"(CI99) TRANSACAO TEMPORARIAMENTE INDISPONIVEL.","excecao":"CicsAbend: ASRA"}}
-sh-4.2$ grep -h "CI099" */server.log* | tail -1
{"integracao":{"codigo":"CI099","mensagem":"(CI99) TRANSACAO TEMPORARIAMENTE INDISPONIVEL.","excecao":"CicsAbend: ASRA"}}
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ grep -B12 "CI099" */server.log* | grep -o "cpf=[0-9]*" | sort | uniq -c
-sh-4.2$
-sh-4.2$


Roger Costa Machado
12:35
Sim.
Antonio Coelho Guimaraes Filho
12:35
Eu tô chamando os cara direto aqui via API, né?
Eu tenho um problema na infraestrutura desse cara aqui entendeu do CIPES
Você precisa cadastrar?
Roger Costa Machado
12:35
Entendi.
Antonio Coelho Guimaraes Filho
12:35
Eu consigo pegar o servidor deles, eu acho.
Roger Costa Machado
12:35
ele pode ou ele faz uma chamada via direto né ou via barramento ou via Six web né
Antonio Coelho Guimaraes Filho
12:35
Não sei se resolveria.
Eu não sei te falar porque eu não sou de lá, aí eu não sei te falar como é que eles fazem essa mágica aí.
Roger Costa Machado
12:35
Central.
Hope.
Ajudaria se.
Antonio Coelho Guimaraes Filho
12:35
Eu consigo pegar o servidor, que onde está publicado essa API aqui, deixa eu pegar aqui, quer ver?
pegar lá no API Manager para saber qual que onde que tá apontando qual back end
Vicki.
Produção, pesquisa cadastral.
Vicente Teixeira Fernandes
12:36
Patrícia.
Antonio Coelho Guimaraes Filho
12:36
Ohh, ele está chamando esse carinha aqui, ohh.
Vicente Teixeira Fernandes
12:36
Adriana.
Patricia Vourakis Barbosa Braga
12:36
Oi, Vicente.
Vicente Teixeira Fernandes
12:36
Eu estou indo buscar meu filho na escola porque os ônibus estão de greve.
Patricia Vourakis Barbosa Braga
12:36
And.
Meu Deus.
