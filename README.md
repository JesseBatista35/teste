grep ' ERROR ' $LOG | cut -c1-250 | sort -k5 | uniq -c -f4 | head -n 20
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8080/opi-relatorio/
