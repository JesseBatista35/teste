Marcio, olhei o log do Check Deployments [JBOSS] do internet (caddeapllx2854) e ele passou sem erro:

PLAY RECAP — failed=0
Valida deployments: "All assertions passed"
Jboss is Running: ok | Apache (httpd-eap): subiu

Pela esteira o servidor do internet está no ar, deploy validado e Apache ativo — a parte de subida/deploy está saudável, não tem o que corrigir aí.

Me diz exatamente o que você está vendo pra eu te ajudar certo: é o servidor não subir, ou é alguma função dentro da aplicação (login, uma tela, acento)? Se for comportamento da aplicação, cai nas frentes do fonte (libs SIROT/ceflog no EAP 7.4 e os .xhtml). Me manda o print/log do erro que você está pegando que eu analiso.
