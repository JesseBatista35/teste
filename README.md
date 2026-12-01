Achar a string do movdb003 (no mesmo terminal do pod)
bash
env | grep -iE 'movdb|server=|connection|data source'

Se não aparecer nas variáveis, procure nos appsettings dentro do container:

bash
grep -rilE 'movdb003|server=' /opt/app-root 2>/dev/null | grep -iE 'appsettings|\.json$'

Depois abra o arquivo encontrado (provavelmente appsettings.json / appsettings.TQS.json) e veja o host, a porta e o catálogo da conexão do movdb003.

Com o host em mãos

Rode o mesmo teste trocando IP e porta:

bash
timeout 5 bash -c '</dev/tcp/<HOST>/<PORTA>' && echo OK || echo FALHA
FALHA: se o host for de DES ou um IP que o TQS não alcança, decida com o dev se o TQS deve usar um banco movdb003 de TQS. O mais provável é que seja só ajustar a config. Se o banco for esse mesmo, abra regra de firewall do egress do simov-tqs para ele.
OK: a rede está bem e o problema é a string em si (nome de instância em vez de porta, Initial Catalog errado etc.). Nesse caso, me mande a string e eu reviso.

Uma observação: se a string do movdb003 usar nome de instância (Server=host\INSTANCIA) em vez de host,porta, o client .NET precisa do SQL Browser na UDP 1434, que costuma estar bloqueada. Isso também dá error: 40. Se for o caso, a correção é trocar pela porta fixa.
