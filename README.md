No standalone.conf, adiciona o bloco (com os dois parâmetros, incluindo o sun.jnu.encoding que o Marcio sugeriu):

bash
sudo su -
cd /opt/jboss-eap/bin
cp standalone.conf standalone.conf.bkp

Adiciona no fim do standalone.conf:

bash
# SIGSJ - encoding ISO-8859-1 (SIROT/mainframe)
case "$JAVA_OPTS" in
    *"-Dfile.encoding=ISO-8859-1"*)
        ;;
    *)
        JAVA_OPTS="$JAVA_OPTS -Dfile.encoding=ISO-8859-1 -Dsun.jnu.encoding=ISO-8859-1"
        ;;
esac
export JAVA_OPTS

Depois reinicia o JBoss e confere:

bash
ps -ef | grep java | grep -i jboss | grep -o "file.encoding=[^ ]*"

Tem que aparecer file.encoding=ISO-8859-1.

⚠️ Importante: commitar esse standalone.conf no repo da esteira do internet também, senão a próxima release sobrescreve (foi o que aconteceu antes).

Validação

Depois do restart, o Marcio/Gisele testa o login do internet com o usuário do convênio "8ª REGIÃO - PARÁ E AMAPÁ" — tem que passar sem o pos=103.

Observação: isso resolve o login (dado do SIROT). O acento do menu estático (os 19 .xhtml em UTF-8) continua sendo a frente do dev — são coisas separadas, mas da mesma família.

Quer que eu já te deixe o standalone.conf do internet pronto pra você aplicar, ou vai editar direto na VM?
