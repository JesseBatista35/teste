"11:44:59,007 INFO  [br.gov.caixa.sifec.componentes.integracoes.sipes.rest.operacao.OperacaoSolicitaDadosPesquisaCadastral] (ajp-/10.116.94.187:10859-7) INICIO - solicitaDadosPesquisaCadastralCpf...",
        "11:44:59,007 INFO  [br.gov.caixa.sifec.componentes.conexoes.rest.BaseOperacaoAbstrata] (ajp-/10.116.94.187:10859-7) Comunicando com: https://api.des.caixa:8443/pesquisa-cadastral/v1/pesquisar?cpf=01949318460&fontes=sicow",
        "11:44:59,029 INFO  [br.gov.caixa.sifec.componentes.conexoes.rest.BaseOperacaoAbstrata] (ajp-/10.116.94.187:10859-7) 1 * Client out-bound request",
        "1 > GET https://api.des.caixa:8443/pesquisa-cadastral/v1/pesquisar?cpf=01949318460&fontes=sicow",
        "1 > Content-Type: application/json",
        "1 > Accept: application/json",
        "1 > ApiKey: l714f9532275eb495c85015a769ab99181",
        "1 > Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCIgOiAiSldUIiwia2lkIiA6ICJNRmVKNjVfRC14cU55M1Zta01Ib01WS1NjZlA3S21ZazdtVjBJaEsta0F3In0.eyJqdGkiOiI1MGQ0YWMzMi00MTM3LTQwYzYtOTY3ZC00Y2U1NDMwMDQ0NGUiLCJleHAiOjE3OTYxMzY1OTgsIm5iZiI6MCwiaWF0IjoxNzk2MTM2Mjk4LCJpc3MiOiJodHRwczovL2xvZ2luLmRlcy5jYWl4YS9hdXRoL3JlYWxtcy9pbnRyYW5ldCIsImF1ZCI6ImNsaS1zZXItZmVjIiwic3ViIjoiMzZmNWQ1NGEtMmQ5Ny00NDY4LTljM2UtMDI5YjI1MTFmMDQ1IiwidHlwIjoiQmVhcmVyIiwiYXpwIjoiY2xpLXNlci1mZWMiLCJhdXRoX3RpbWUiOjAsInNlc3Npb25fc3RhdGUiOiI3Yzc1MjY2Ni0xMDc4LTQwMzAtOWNhYS1jOTExMmMwNzQyMzIiLCJhY3IiOiIxIiwiYWxsb3dlZC1vcmlnaW5zIjpbImh0dHA6Ly9sb2NhbGhvc3Q6ODA4MSIsImh0dHA6Ly9kZjczOTBzcjcwMC5kaXJldG9yaW8uY2FpeGE6ODA4MCIsImh0dHA6Ly9zaWZlYy5kZXNlbnZvbHZpbWVudG8uZXh0cmFjYWl4YSIsImh0dHA6Ly9zaWZlYy50cXMuZGVzZW52b2x2aW1lbnRvLmV4dHJhY2FpeGEiLCJodHRwOi8vZGY3Mzkwc3IyNjA6ODA4MCJdLCJyZWFsbV9hY2Nlc3MiOnsicm9sZXMiOlsiRkVDMDE1M0MiLCJNVFJTRE5JTlQiLCJTRVRfU0VSVklDTyIsInVtYV9hdXRob3JpemF0aW9uIiwiRkVDMDE1M0IiXX0sInNjb3BlIjoib3BlcmFjYW9fZmlkdWNpYXJpYSIsImNsaWVudEhvc3QiOiIxMC4xMTYuOTQuMTg3IiwiY2xpZW50SWQiOiJjbGktc2VyLWZlYyIsInNlcnZpY2VfdXNlcm5hbWUiOiJTQ05MRkVDRCIsInByZWZlcnJlZF91c2VybmFtZSI6InNlcnZpY2UtYWNjb3VudC1jbGktc2VyLWZlYyIsImNsaWVudEFkZHJlc3MiOiIxMC4xMTYuOTQuMTg3IiwiZW1haWwiOiJzZXJ2aWNlLWFjY291bnQtY2xpLXNlci1mZWNAcGxhY2Vob2xkZXIub3JnIn0.NI3SB5slylWzJi-o-rG39xfqYEGrHW3bKnbej23xbrBWyf9grpn-_ZvH_F98paIzSmzCLIpYK57st88lJiCf3hqsRCMqsUnO1CYoe-Hhp2eo1PKFSsJqgIso8E5mojKzWchj52W6fp7iwcgOxm5JsCBDEdyVU2qUtR8A-a6K5sBRljasJ0ESb_GOgzaBNE5A0aNdxo4mfn-ZiLo6SLiRRMM0mV-y8h7LjgtSIRg6qwJTOSH7SX-skxu37YtQTPTPCHYnyoE3kghkNuquD05k0btTdJgRukVfsRoLfBS3kmV0ulcPuMxpJ_8awxxpTnln4aCx7JPvQ7F7KmTuCyhZWA",
        "",
        "11:44:59,193 INFO  [br.gov.caixa.sifec.componentes.conexoes.rest.BaseOperacaoAbstrata] (ajp-/10.116.94.187:10859-7) 1 * Client in-bound response",
        "1 < 500",
        "1 < Server: API Gateway",
        "1 < Connection: close",
        "1 < Content-Length: 121",
        "1 < Date: Tue, 01 Dec 2026 14:44:59 GMT",
        "1 < Content-Type: application/json",
        "1 < ",
        "{\"integracao\":{\"codigo\":\"CI099\",\"mensagem\":\"(CI99) TRANSACAO TEMPORARIAMENTE INDISPONIVEL.\",\"excecao\":\"CicsAbend: ASRA\"}}",

Jesse Mouta Pereira Batista
12:28
Three.
Hmm.
Antonio Coelho Guimaraes Filho
12:28
O meu é CCR, que está dentro do CIPEC, não é? Ele é que depois é dentro do CIPEC. Mas isso aqui não tem a ver com CCR não, tá, Patrícia? Tem a ver com essa integração aqui, não é?
Patricia Vourakis Barbosa Braga
12:28
Sim.
Está, eles estão tomando erro 500.
Antonio Coelho Guimaraes Filho
12:28
I think you.
Patricia Vourakis Barbosa Braga
12:28
Você consegue auxiliar aqui numa verificação?
Jesse Mouta Pereira Batista
12:28
Consigo é qual que é o sifec ou o CCR?
Antonio Coelho Guimaraes Filho
12:29
Não aqui, na verdade, eu estou chamando pelo sifec, mas é um pacote dentro do CCR. Mas eu estou chamando os caras direto aqui. Oh, Jose, Jose, tudo bom, amigão?
Jesse Mouta Pereira Batista
12:29
Tudo bem, e você, Antonio?
Antonio Coelho Guimaraes Filho
12:29
Estou chamando os caras via postman direto, está vendo? Sem passar pela aplicação.
Tá vendo que eu estou chamando a Ping direto e eu estou tomando esse 500 aqui, Siks aqui. Por isso que eu chamei o Vicente, mas o Vicente falou que não é com ele, que está dando erro de Sousa Band aqui.
Jesse Mouta Pereira Batista
12:29
Mm-hmm. So then can't sing.
Antonio Coelho Guimaraes Filho
12:29
E aí que eu estou falando para a Patrícia é que a gente está com a demanda de é calamidade pública, não é daquele problema que aconteceu lá no sul.
Jesse Mouta Pereira Batista
12:29
Mhm.
Antonio Coelho Guimaraes Filho
12:29
E a gente não consegue implantar porque não consegue ter sair validar. O gestor não consegue, entendeu? E aí não é só um sifé que está tendo esse problema, está sipeniceta tomando esse erro. Monte sistema tomando esse erro.
Jesse Mouta Pereira Batista
12:29
No.
Não entendi, então deixa eu dar uma olhada aqui rapidinho.
Antonio Coelho Guimaraes Filho
12:29
Aí não tem a ver nem com nossa aplicação, entendeu? Tem a ver com aplicação dos caras lá, dessa pesquisa cadastral aqui.
Jesse Mouta Pereira Batista
12:29
ele se comunica aí com
Antonio Coelho Guimaraes Filho
12:30
Eu chamo aqui via pay manager, não é?
Jesse Mouta Pereira Batista
12:30
I think I'll be managed that.
Antonio Coelho Guimaraes Filho
12:30
É.
Eu chamo eles de API manager e aí eu recebo esse retorno da API deles.
Jesse Mouta Pereira Batista
12:30
Done.




<img width="1289" height="729" alt="image" src="https://github.com/user-attachments/assets/4f0b32b7-2daa-48ca-a005-31232b582bab" />


<img width="1032" height="555" alt="image" src="https://github.com/user-attachments/assets/7a771d6e-3a8e-4d2c-be75-fe7bb2884c24" />



Jesse Mouta Pereira Batista
12:30
tá você consegue mandar porque eu não tô nessa sala aí
Antonio Coelho Guimaraes Filho
12:30
Consigo. Deixa eu te mandar aqui nessa salinha que a gente tá aqui. Esse aqui é o log do nosso servidor, tá lado 105.
Jesse Mouta Pereira Batista
12:30
So.
Back.
Believe.
Antonio Coelho Guimaraes Filho
12:31
Mas essas máquinas novas que eu me migrou, né? Só que eu te falo assim, não tem a ver com a gente, tá? Tem a ver com a máquina dos caras lá, que tá o CIPES plugado.
Jesse Mouta Pereira Batista
12:31
Mm-hmm.
I thank you all.
Antonio Coelho Guimaraes Filho
12:31
Por que eu te falo isso? Porque o PNC, o PNC não foi migrado, eu acho, não é?
Jesse Mouta Pereira Batista
12:31
Penis ser, penis ser, não tenho certeza.
Antonio Coelho Guimaraes Filho
12:31
Ó, o penic tá tomando mesmo toco ó, tá? Mostrei pra Patrícia e pro aqui ó, se você pegar aqui, o penic tá tomando mesmo toco
E é e eu e Eu Acredito que não esteja no mesmo servidor nosso não, porque aqui é devops e tal, acho que não está nem no.
Jesse Mouta Pereira Batista
12:31
Uh-huh.
Antonio Coelho Guimaraes Filho
12:31
Vocês estão devops nessa chamada aqui, que eles tem legado e novo.
Jesse Mouta Pereira Batista
12:31
Uh-huh.
Antonio Coelho Guimaraes Filho
12:31
Mas tá bem?
Jesse Mouta Pereira Batista
12:31
Certo, sim, transação temporariamente indisponível.
Antonio Coelho Guimaraes Filho
12:32
É CI 99, isso aqui é a mesma chamada que eu estou fazendo, está?
Jesse Mouta Pereira Batista
12:32
And.
Pode.
Star.
Pode ser?
Pode ser que tenha caído alguma regra aí, viu pessoal? A gente tem que tem que dar uma avaliada.
Antonio Coelho Guimaraes Filho
12:32
E o que eu falei para o Vicente que está intermitente, está na sexta-feira eu estava tomando esse toco.
Patricia Vourakis Barbosa Braga
12:32
Okay.
Jesse Mouta Pereira Batista
12:32
Mhm
