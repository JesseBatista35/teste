for ip in 100 104; do curl -s --connect-timeout 5 --interface ens256 telnet://192.168.224.$ip:2049 </dev/null >/dev/null 2>&1; echo "ens256 -> .$ip: rc=$?"; done
for ip in 100 104; do curl -s --connect-timeout 5 --interface ens192 telnet://192.168.224.$ip:2049 </dev/null >/dev/null 2>&1; echo "ens192 -> .$ip: rc=$?"; done
