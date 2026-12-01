No arquivo jboss/standalone.conf (ou standalone.conf do repo de config), adiciona no fim do arquivo estas duas linhas:

bash
# SIGSJ - encoding ISO-8859-1 (SIROT/mainframe)
JAVA_OPTS="$JAVA_OPTS -Dfile.encoding=ISO-8859-1 -Dsun.jnu.encoding=ISO-8859-1"
