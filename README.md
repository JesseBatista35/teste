# período que esses logs cobrem (para saber desde quando é 100% falha)
ls -l --time-style=long-iso sifec-intranet5_lx0067/server.log*
grep -m1 -oE "^[0-9]{2}:[0-9]{2}:[0-9]{2}" sifec-intranet5_lx0067/server.log.1

# CPFs consultados (com janela maior)
grep -B25 "CI099" sifec-intranet5_lx0067/server.log* | grep -o "cpf=[0-9]*" | sort | uniq -c
