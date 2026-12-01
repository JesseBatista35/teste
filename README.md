ls -laR --time-style=full-iso /opt/jboss-eap/modules/com/
find /opt/jboss-eap/modules/com -name module.xml -exec echo "== {}" \; -exec cat {} \;
