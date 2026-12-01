
-sh-4.2$
-sh-4.2$ env | grep -iE 'movdb|server=|connection|data source'
SSH_CONNECTION=10.122.150.31 38780 10.122.155.62 22
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ grep -rilE 'movdb003|server=' /opt/app-root 2>/dev/null | grep -iE 'appsettings|\.json$'
-sh-4.2$
-sh-4.2$
-sh-4.2$ timeout 5 bash -c '</dev/tcp/<HOST>/<PORTA>' && echo OK || echo FALHA
bash: -c: line 0: erro de sintaxe próximo do `token' não esperado `newline'
bash: -c: line 0: `</dev/tcp/<HOST>/<PORTA>'
FALHA
-sh-4.2$
