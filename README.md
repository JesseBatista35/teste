Alterar o valor das variáveis abaixo, no ambiente de DES1, DES2 por favor

"SICCR_PJ_TESTE_MOCK_RETORNO_SICLI" => {
                "boot-time" => true,
                "value" => "false"
            },
"SICCR_PJ_IS_SICLI_REST_MOCK" => {
                "boot-time" => true,
                "value" => "false"
            },



no teams

Thiago Pereira de Mattos
 
Boa tarde
 


"SICCR_PJ_TESTE_MOCK_RETORNO_SICLI" => {

                "boot-time" => true,

                "value" => "false"

            },

"SICCR_PJ_IS_SICLI_REST_MOCK" => {

                "boot-time" => true,

                "value" => "false"

            },
 
sobre essa solicitação
 
poderia me passar por gentilzie se aplicação esta na esteira qual o modulo qual a library, ou se for vm pode me informar o hostname? 
 
Opa Boa Tarde Jesse
 
essa solicitação é para o SICCR dentro do SIFEC - o servidor é jboss
 
tem o hostname dele ai? 
 
eu ja fiz outras solicitações de exemplo
 
REQ000145879260 --> essa foi so para atualizar o SIFEC 4
 
Jesse Mouta Pereira Batista
tem o hostname dele ai?
não sei ao certo o nome da host
 
Thiago Pereira de Mattos
REQ000145879260 --> essa foi so para atualizar o SIFEC 4
com essa req de exemplo da para conseguir essas informações ?
 
sim. da pra pegar aqui muito obrigado



Prezados,

Realizado o ajuste conforme evidência

[jboss@sbrdeapllx0001 configuration]$ diff domain.xml backup/domain.xml.WO0000081625944.09092026
58945,58946c58945,58946
<                 <property name="SICCR_PJ_TESTE_MOCK_RETORNO_SICLI" value="false" boot-time="true"/>
<                 <property name="SICCR_PJ_IS_SICLI_REST_MOCK" value="false" boot-time="true"/>
---
>                 <property name="SICCR_PJ_TESTE_MOCK_RETORNO_SICLI" value="true" boot-time="true"/>
>                 <property name="SICCR_PJ_IS_SICLI_REST_MOCK" value="true" boot-time="true"/>



Att




 
