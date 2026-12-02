
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$ sudo nmcli con up ens256
Erro: Ativação da conexão falhou: A configuração IP não pode estar reservada (nenhum endereço disponível, timeout, etc)
Dica: use “journalctl -xe NM_CONNECTION=9f45e94f-1726-dd68-8a33-8022f72b550f + NM_DEVICE=ens256” para obter mais detalhes.
[p585600@caddeapllx1790 ~]$ ^C
[p585600@caddeapllx1790 ~]$ ip -br addr show ens256
ens256           UP             fe80::250:56ff:fe82:249d/64
[p585600@caddeapllx1790 ~]$
