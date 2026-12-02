# no 1790: quando e como o IP 10.188 entrou
sudo ls -l --time-style=full-iso /etc/NetworkManager/system-connections/
sudo journalctl -u NetworkManager --since "2026-11-01" | grep -iE "10\.188|ens256" | head -50
sudo grep -rl "10.188.15.58" /etc 2>/dev/null
