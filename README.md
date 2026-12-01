Beleza, vamos direto no arquivo — e mais simples: uma linha só, igual à linha da lib que já funciona (ela fica no fim e sempre pega). O heredoc falhou porque o sudo su - entrou junto e bagunçou.

Abre o arquivo:

bash
sudo su -
vi /opt/jboss-eap/bin/standalone.conf

Vai até o fim do arquivo (atalho: G). A última linha é:

JAVA_OPTS="$JAVA_OPTS -Djava.library.path=/apl/sigsj/lib"

Posiciona nela, aperta o (abre linha nova embaixo) e cola exatamente isto:

JAVA_OPTS="$JAVA_OPTS -Dfile.encoding=ISO-8859-1 -Dsun.jnu.encoding=ISO-8859-1"

Salva e sai: Esc depois :wq e Enter.

Confere:

bash
tail -3 /opt/jboss-eap/bin/standalone.conf

Tem que mostrar a linha nova do file.encoding logo depois da linha da lib.

Reinicia e espera subir:

bash
systemctl restart jboss-eap-standalone
sleep 40
ps -ef | grep java | grep -i jboss | grep -o "file.encoding=[^ ]*"

Agora tem que aparecer file.encoding=ISO-8859-1.

Fiz com linha simples (sem o case) porque é mais fácil de editar na mão e ela fica no fim, fora do if, então aplica sempre — igualzinho à linha da lib que já está pegando. Me manda o tail e o ps.
