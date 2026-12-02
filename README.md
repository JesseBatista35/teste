ps -ef | grep -i '[j]boss' | grep -o 'jboss.home.dir=[^ ]*\|jboss.domain.base.dir=[^ ]*' | sort -u

find / -name domain.xml -path '*configuration*' 2>/dev/null | grep -v backup
