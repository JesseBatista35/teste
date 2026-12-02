
[root@caddeapllx955 ~]#
[root@caddeapllx955 ~]# mkdir -p /usr/share/fonts/lucida
[root@caddeapllx955 ~]# scp p585600@10.116.88.96:'/opt/jboss/jdk1.6.0_45/jre/lib/fonts/Lucida*.ttf' /usr/share/fonts/lucida/
***********************************************************************
(1) - Este e um computador privado de propriedade da Caixa Economica
Federal. Usuarios autorizados e nao autorizados nao possuem direitos de
divulgar as informacoes contidas aqui.
(2) - Ao fazer uso do sistema, o usuario esta ciente que pode estar
sendo monitorado, interceptado e auditado pelo departamento competente
da Caixa Economica Federal.
(3) - O uso nao autorizado ou improprio deste sistema pode resultar em
um processo disciplinar administrativo e/ou punicao atraves de acoes
civis ou criminais. Ao continuar o uso deste sistema, indica que voce
esta ciente e concordando com os termos e condicoes acima descritos.

Pressione <Control+D> IMEDIATAMENTE se voce nao concorda com as
condicoes deste aviso
***********************************************************************
p585600@10.116.88.96's password:
LucidaBrightDemiBold.ttf                                                                                                                                        100%   73KB  24.4MB/s   00:00
LucidaBrightDemiItalic.ttf                                                                                                                                      100%   73KB  33.7MB/s   00:00
LucidaBrightItalic.ttf                                                                                                                                          100%   79KB  31.6MB/s   00:00
LucidaBrightRegular.ttf                                                                                                                                         100%  337KB  66.5MB/s   00:00
LucidaSansDemiBold.ttf                                                                                                                                          100%  310KB  68.7MB/s   00:00
LucidaSansRegular.ttf                                                                                                                                           100%  682KB  91.3MB/s   00:00
LucidaTypewriterBold.ttf                                                                                                                                        100%  229KB  59.3MB/s   00:00
LucidaTypewriterRegular.ttf                                                                                                                                     100%  237KB   3.1MB/s   00:00
[root@caddeapllx955 ~]# scp p585600@10.116.88.96:'/opt/jboss/jdk1.6.0_45/jre/lib/oblique-fonts/Lucida*.ttf' /usr/share/fonts/lucida/
***********************************************************************
(1) - Este e um computador privado de propriedade da Caixa Economica
Federal. Usuarios autorizados e nao autorizados nao possuem direitos de
divulgar as informacoes contidas aqui.
(2) - Ao fazer uso do sistema, o usuario esta ciente que pode estar
sendo monitorado, interceptado e auditado pelo departamento competente
da Caixa Economica Federal.
(3) - O uso nao autorizado ou improprio deste sistema pode resultar em
um processo disciplinar administrativo e/ou punicao atraves de acoes
civis ou criminais. Ao continuar o uso deste sistema, indica que voce
esta ciente e concordando com os termos e condicoes acima descritos.

Pressione <Control+D> IMEDIATAMENTE se voce nao concorda com as
condicoes deste aviso
***********************************************************************
p585600@10.116.88.96's password:
LucidaSansDemiOblique.ttf                                                                                                                                       100%   89KB  30.2MB/s   00:00
LucidaSansOblique.ttf                                                                                                                                           100%  248KB  61.6MB/s   00:00
LucidaTypewriterBoldOblique.ttf                                                                                                                                 100%   62KB  32.3MB/s   00:00
LucidaTypewriterOblique.ttf                                                                                                                                     100%  134KB  43.4MB/s   00:00
[root@caddeapllx955 ~]#
[root@caddeapllx955 ~]#
[root@caddeapllx955 ~]# chmod 644 /usr/share/fonts/lucida/*.ttf
fc-cache -f
[root@caddeapllx955 ~]#
[root@caddeapllx955 ~]#
[root@caddeapllx955 ~]#
[root@caddeapllx955 ~]# fc-list | grep -i lucida
/usr/share/fonts/lucida/LucidaSansDemiOblique.ttf: Lucida Sans:style=Demibold Oblique
/usr/share/fonts/lucida/LucidaBrightDemiBold.ttf: Lucida Bright:style=Demibold
/usr/share/fonts/lucida/LucidaTypewriterOblique.ttf: Lucida Sans Typewriter:style=Oblique
/usr/share/fonts/lucida/LucidaTypewriterBoldOblique.ttf: Lucida Sans Typewriter:style=Bold Oblique
/usr/share/fonts/lucida/LucidaBrightItalic.ttf: Lucida Bright:style=Italic
/usr/share/fonts/lucida/LucidaSansRegular.ttf: Lucida Sans:style=Regular
/usr/share/fonts/lucida/LucidaSansOblique.ttf: Lucida Sans:style=Oblique
/usr/share/fonts/lucida/LucidaBrightRegular.ttf: Lucida Bright:style=Regular
/usr/share/fonts/lucida/LucidaBrightDemiItalic.ttf: Lucida Bright:style=Demibold Italic
/usr/share/fonts/lucida/LucidaTypewriterBold.ttf: Lucida Sans Typewriter:style=Bold
/usr/share/fonts/lucida/LucidaSansDemiBold.ttf: Lucida Sans:style=Demibold
/usr/share/fonts/lucida/LucidaTypewriterRegular.ttf: Lucida Sans Typewriter:style=Regular
[root@caddeapllx955 ~]# systemctl restart jboss-eap-standalone
[root@caddeapllx955 ~]#
