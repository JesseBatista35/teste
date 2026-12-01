Duas coisas:

O bloco de encoding não entrou no arquivo — olha o tail: ele termina na linha da lib nativa, sem o bloco do file.encoding. O cat >> não foi aplicado.
Por isso o ps voltou vazio (ainda sem file.encoding). (Também pode ter sido cedo demais após o restart, mas o motivo principal é o arquivo.)

Roda o append de novo, exatamente assim (copia o bloco inteiro de uma vez, incluindo o EOF final):

bash
sudo su -
cat >> /opt/jboss-eap/bin/standalone.conf <<'EOF'

# SIGSJ - encoding ISO-8859-1 (SIROT/mainframe)
case "$JAVA_OPTS" in
    *"-Dfile.encoding=ISO-8859-1"*)
        ;;
    *)
        JAVA_OPTS="$JAVA_OPTS -Dfile.encoding=ISO-8859-1 -Dsun.jnu.encoding=ISO-8859-1"
        ;;
esac
export JAVA_OPTS
EOF

Confere se entrou (agora tem que terminar no export JAVA_OPTS):

bash
tail -12 /opt/jboss-eap/bin/standalone.conf

Reinicia e espera o JBoss subir (uns 30–40s):

bash
systemctl restart jboss-eap-standalone
sleep 40
ps -ef | grep java | grep -i jboss | grep -o "file.encoding=[^ ]*"

Agora tem que aparecer file.encoding=ISO-8859-1. Me manda a saída do tail e do ps.
