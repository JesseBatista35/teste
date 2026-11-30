
[p585600@caddeapllx1790 ~]$
[p585600@caddeapllx1790 ~]$ for ip in 100 104; do curl -s --connect-timeout 5 --interface ens256 telnet://192.168.224.$ip:2049 </dev/null >/dev/null 2>&1; echo "ens256 -> .$ip: rc=$?"; done
for ip in 100 104; do curl -s --connect-timeout 5 --interface ens192 telnet://192.168.224.$ip:2049 </dev/null >/dev/null 2>&1; echo "ens192 -> .$ip: rc=$?"; done
ens256 -> .100: rc=28
ens256 -> .104: rc=28
ens192 -> .100: rc=28
ens192 -> .104: rc=28
[p585600@caddeapllx1790 ~]$
