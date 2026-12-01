Patricia Vourakis Barbosa Braga
12:38
Oh.
Roger Costa Machado
12:38
Não, o problema não abaixa não.
Jesse Mouta Pereira Batista
12:38
Não é?
Patricia Vourakis Barbosa Braga
12:38
Tá, só um minuto.
Antonio Coelho Guimaraes Filho
12:38
E aí, Patrícia, qualquer coisa, era bom colocar a galera do CIPES na sala, porque aí está aí.
Patricia Vourakis Barbosa Braga
12:38
Pois é, você conhece alguém, Antonio, porque eu não?
Antonio Coelho Guimaraes Filho
12:38
Central Central Pace.
Não, cipés, deixa eu ver aqui se eu consigo algum lugar aqui saber que é um time, porque.
Roger Costa Machado
12:38
Mhm.
Antonio Coelho Guimaraes Filho
12:38
É, eu não converso com a galera lá, não é? Tem muito tempo que a gente não mexe nessa page deles.
Patricia Vourakis Barbosa Braga
12:38
Uh-huh.
Antonio Coelho Guimaraes Filho
12:38
Show over aqui.
Roger Costa Machado
12:38
O que eu conheço é o Alexandre, deixa eu ver se ele tá no ar, tá online.
And.
Patricia Vourakis Barbosa Braga
12:38
Eu tô vendo o
O preposto.
Antonio Coelho Guimaraes Filho
12:38
ver se eu consigo achar aqui o time lá né não sei quem é o time
Patricia Vourakis Barbosa Braga
12:38
That.
Roger Costa Machado
12:38
Ah, eu acho que esse cara tava lá nesse fogo aqui.
132 pessoas aqui Alexandre Alexandre Vieira Fernandes
Alexandre Vieira Fernandes de Lima.
Santos.
Patricia Vourakis Barbosa Braga
12:39
Deixa eu ver se ele tá
Roger Costa Machado
12:39
Só se a gente chamou o preposto de.
Antonio Coelho Guimaraes Filho
12:39
Thanks.
Roger Costa Machado
12:39
Main frame.
Patricia Vourakis Barbosa Braga
12:39
eu tô vendo quem é que tá no turno só um minuto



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
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ ls -l --time-style=long-iso sifec-intranet5_lx0067/server.log*
-rw-rw-r-- 1 jboss jboss  1760901 2026-12-01 12:36 sifec-intranet5_lx0067/server.log
-rw-rw-r-- 1 jboss jboss 10493463 2026-12-01 12:10 sifec-intranet5_lx0067/server.log.1
-rw-rw-r-- 1 jboss jboss 10667118 2026-12-01 11:44 sifec-intranet5_lx0067/server.log.2
-rw-rw-r-- 1 jboss jboss 10485922 2026-12-01 11:43 sifec-intranet5_lx0067/server.log.3
-sh-4.2$
-sh-4.2$
-sh-4.2$ grep -m1 -oE "^[0-9]{2}:[0-9]{2}:[0-9]{2}" sifec-intranet5_lx0067/server.log.1
11:44:10
-sh-4.2$ grep -B25 "CI099" sifec-intranet5_lx0067/server.log* | grep -o "cpf=[0-9]*" | sort | uniq -c
     20 cpf=01949318460
-sh-4.2$

