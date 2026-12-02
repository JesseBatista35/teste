No log do pod o erro é diferente: TimedOut, status 0, 10 s. Lá não chegou resposta nenhuma, nem o 404. Pode ser o mesmo problema do SIGOC (resposta lenta) ou um segundo problema no caminho do pod (HTTP/TLS depois do TCP). O teste de porta só prova o handshake TCP. Rode do pod:

bash
POD=$(oc get pods -n sipgc-des --no-headers | grep informacoes | grep Running | awk '{print $1}' | head -1); date
oc exec -it $POD -n sipgc-des -- bash -c "curl -sk -m 20 -o /dev/null -w 'http=%{http_code} connect=%{time_connect} tls=%{time_appconnect} total=%{time_total}\n' 'https://des.sigoc.caixa/sigoc-web/rest/prestadores?matricula=F579079&pagina=1'"

Se não tiver curl na imagem, use:

bash
oc exec -it $POD -n sipgc-des -- bash -c "timeout 15 openssl s_client -connect des.sigoc.caixa:443 -servername des.sigoc.caixa -brief </dev/null"

Como ler o resultado:

http=404 rápido: a rede está ok, e o SIGOC está sem o endpoint. Leve ao time do SIGOC.
connect ok, mas tls vazio ou timeout: o TCP abre e o resto não passa. Aí volta para a CETEL, para verificar se há inspeção ou bloqueio após o handshake. Peça o log do firewall para o IP de origem 10.116.222.85 e o destino 10.116.26.110:443, nesse horário.
Erro de certificado no openssl: é questão de truststore, e eu ajudo a tratar na esteira.

Para o Pablo e a Livia
