É a opção que deixa idêntico ao legado. Na VM do intranet (caddeapllx955):

bash
sudo su -
mkdir -p /usr/share/fonts/lucida

# puxa as fontes Lucida do legado (10.116.88.96)
scp p585600@10.116.88.96:'/opt/jboss/jdk1.6.0_45/jre/lib/fonts/Lucida*.ttf' /usr/share/fonts/lucida/
scp p585600@10.116.88.96:'/opt/jboss/jdk1.6.0_45/jre/lib/oblique-fonts/Lucida*.ttf' /usr/share/fonts/lucida/

chmod 644 /usr/share/fonts/lucida/*.ttf
fc-cache -f

# confirma
fc-list | grep -i lucida

Tem que aparecer Lucida Sans (e as outras).

Reinicia o JBoss (o AWT lê as fontes no startup):

bash
systemctl restart jboss-eap-standalone
