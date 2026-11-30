
-bash: IP_ingress_LB: No such file or directory
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$ ssh 10.222.149.10
^C
[p585600@cadsvitrlx100 ~]$ ssh 10.245.122.6
The authenticity of host '10.245.122.6 (10.245.122.6)' can't be established.
ED25519 key fingerprint is SHA256:Riai8Dvycr2CcvhY/3VlwILApI2wokVq6QDazR6Bv+E.
This key is not known by any other names
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '10.245.122.6' (ED25519) to the list of known hosts.

Authorized uses only. All activity may be monitored and reported.
p585600@10.245.122.6: Permission denied (publickey).
[p585600@cadsvitrlx100 ~]$ ssh 10.245.122.6

Authorized uses only. All activity may be monitored and reported.
p585600@10.245.122.6: Permission denied (publickey).
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$
[p585600@cadsvitrlx100 ~]$ ssh 10.245.122.6

Authorized uses only. All activity may be monitored and reported.
p585600@10.245.122.6: Permission denied (publickey).
[p585600@cadsvitrlx100 ~]$


Microsoft Windows [versão 10.0.26200.9911]
(c) Microsoft Corporation. Todos os direitos reservados.

C:\Users\p585600>nslookup siiga-frontend-gestao-canais.des.caixa
Servidor:  dfaddssd001.corp.caixa.gov.br
Address:  10.222.149.10

Nome:    siiga-frontend-gestao-canais.des.caixa
Address:  10.245.112.6


C:\Users\p585600>nslookup siiga-frontend-mfe-gestao-canais.des.caixa
Servidor:  dfaddssd001.corp.caixa.gov.br
Address:  10.222.149.10

*** dfaddssd001.corp.caixa.gov.br não encontrou siiga-frontend-mfe-gestao-canais.des.caixa: Non-existent domain

C:\Users\p585600>nslookup siiga-frontend-gestao-canais.tqs.caixa
Servidor:  dfaddssd001.corp.caixa.gov.br
Address:  10.222.149.10

Nome:    siiga-frontend-gestao-canais.tqs.caixa
Address:  10.245.112.6


C:\Users\p585600>
C:\Users\p585600>kubectl -n <ns> get ingress,virtualservice,gateway,svc,endpoints -o wide
O sistema não pode encontrar o arquivo especificado.

C:\Users\p585600>kubectl -n <ns> get ingress -o yaml | grep -iE 'host|ingressClass|secretName'
O sistema não pode encontrar o arquivo especificado.

C:\Users\p585600>kubectl -n <ns> get ingress -o yaml | grep -iE 'host|ingressClass|secretName'
O sistema não pode encontrar o arquivo especificado.

C:\Users\p585600>curl -vk https://<IP_ingress_LB>/ -H 'Host: siiga-frontend-gestao-canais.des.caixa'
O sistema não pode encontrar o arquivo especificado.

C:\Users\p585600>^A
