cd /logs/jboss-eap/hc/servers

# 1. Quantas falhas CI099 por instância/arquivo (pega os rotacionados também)
grep -c "CI099" */server.log* 2>/dev/null | grep -v ":0$"

# 2. Status de todas as respostas da pesquisa cadastral (200 x 500), com o arquivo
grep -A10 "pesquisa-cadastral/v1/pesquisar" */server.log* | grep -E "1 < [0-9]{3}$" | sort | uniq -c

# 3. Primeira e última ocorrência do erro (para saber desde quando)
grep -h "CI099" */server.log* | head -1
grep -h "CI099" */server.log* | tail -1

# 4. CPFs que falharam x que funcionaram (dado x região)
grep -B12 "CI099" */server.log* | grep -o "cpf=[0-9]*" | sort | uniq -c
