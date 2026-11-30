Isso lembra o caso do SISME no caddeapllx2781, que foi resolvido pela rede de backup. Pode ser que o caminho certo até o Isilon seja pelo ens256. O teste abaixo força a saída pela placa de backup e não precisa de root:

bash
for ip in 100 104; do printf "via ens256 -> 192.168.224.$ip: "; timeout 5 curl -s --interface ens256 telnet://192.168.224.$ip:2049 </dev/null >/dev/null 2>&1; [ $? -eq 124 -o $? -eq 0 ] && echo "verificar" || echo "codigo $?"; done

Como o retorno do curl com telnet confunde, este outro é mais claro de ler:

bash
timeout 5 curl -v --interface ens256 telnet://192.168.224.100:2049 </dev/null 2>&1 | grep -iE "connected|timed out|refused|unreachable"

Como ler o resultado:

Aparece Connected to 192.168.224.100: o Isilon está acessível pela rede de backup e o problema é rota na VM. Falta uma rota estática para 192.168.224.0/24 saindo pelo ens256. Isso é ajuste de rede da VM (CETEL ou infra, como no SISME) e não tem relação com o incidente do OKD.
Timeout também: a VM não chega no Isilon por nenhuma placa. Aí entra no incidente geral do storage/rede, com a evidência de que nenhum IP do pool responde na 2049.

Uma observação sobre o OKD: lá alguns nós ainda montam e outros recebem access denied, então o Isilon responde para parte dos clientes. Ou seja, o Isilon não está totalmente fora, e o teste pelo ens256 decide se a VM é um problema separado ou parte do mesmo incidente.
