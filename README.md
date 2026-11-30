
192.168.224.107: FALHA
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$ for ip in 100 104; do printf "via ens256 -> 192.168.224.$ip: "; timeout 5 curl -s --interface ens256 telnet://192.168.224.$ip:2049 </dev/null >/dev/null 2>&1; [ $? -eq 124 -o $? -eq 0 ] && echo "verificar" || echo "codigo $?"; done
via ens256 -> 192.168.224.100: verificar
via ens256 -> 192.168.224.104: verificar
[p585600@caddeapllx1790 ~]$ timeout 5 curl -v --interface ens256 telnet://192.168.224.100:2049 </dev/null 2>&1 | grep -iE "connected|timed out|refused|unreachable"
Terminado
[p585600@caddeapllx1790 ~]$ 192.168.224.107: FALHA
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$ for ip in 100 104; do printf "via ens256 -> 192.168.224.$ip: "; timeout 5 curl -s --interface ens256 telnet://192.168.224.$ip:2049 </dev/null >/dev/null 2>&1; [ $? -eq 124 -o $? -eq 0 ] && echo "verificar" || echo "codigo $?"; done
via ens256 -> 192.168.224.100: verificar
via ens256 -> 192.168.224.104: verificar
[p585600@caddeapllx1790 ~]$ timeout 5 curl -v --interface ens256 telnet://192.168.224.100:2049 </dev/null 2>&1 | grep -iE "connected|timed out|refused|unreachable"
Terminado
[p585600@caddeapllx1790 ~]$
^C
[p585600@caddeapllx1790 ~]$
