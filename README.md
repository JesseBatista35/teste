Atenção: rodar o bloco direto no shell não alterou o arquivo — só mexeu na variável da sessão. Precisa colocar o bloco dentro do standalone.conf primeiro, depois reiniciar.

1. Adiciona o bloco no arquivo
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

Confere se entrou:

bash
tail -15 /opt/jboss-eap/bin/standalone.conf
2. Descobre o nome do serviço e reinicia
bash
systemctl list-units --type=service | grep -i jboss

Normalmente é jboss-eap-standalone. Reinicia:

bash
systemctl restart jboss-eap-standalone

(se o nome for outro, troca pelo que apareceu no list-units.)

3. Confirma que pegou
bash
ps -ef | grep java | grep -i jboss | grep -o "file.encoding=[^ ]*"

Tem que aparecer file.encoding=ISO-8859-1.

⚠️ Depois, commita esse standalone.conf no repo da esteira do internet, senão a próxima release apaga.

Me manda a saída do tail e do ps depois do restart que eu confirmo contigo.
