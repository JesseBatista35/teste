sudo su -
ps -ef | grep java | grep -i jboss
# confirma o charset efetivo
PID=$(pgrep -f 'standalone.*sigsj' | tail -1)
jcmd $PID VM.system_properties | grep -E 'file.encoding|sun.jnu.encoding'
