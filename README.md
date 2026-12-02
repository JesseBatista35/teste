Comandos — na VM do intranet (caddeapllx955):

bash
sudo su -
# a fonte existe na VM?
fc-list | grep -i lucida
# lista o que tem instalado (pra ver alternativas)
fc-list | sort | head -40

Comandos — no legado (10.116.88.96 / sspdeapllx0039):

bash
sudo su -
# o legado tinha a Lucida Sans?
fc-list | grep -i lucida
# procura o arquivo da fonte em qualquer lugar
find / -iname "*lucida*" 2>/dev/null
# se o legado setava o parametro de ignorar fonte no jasper:
grep -rli "ignore.missing.font\|lucida" /opt/jboss 2>/dev/null

O que eu vou olhar na saída:

fc-list | grep -i lucida na VM → se vier vazio, confirma a fonte faltando.
No legado: se o find achar um .ttf da Lucida → copiamos pra VM (opção A). Se não achar e o grep mostrar ignore.missing.font → o legado usava a opção B (só setar o parâmetro).

Me cola as saídas dos dois que eu te digo o caminho certo.
