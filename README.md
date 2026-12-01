
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]# getent hosts h6005v020.ad.caixa ; nslookup h6005v020.ad.caixa
;; Got SERVFAIL reply from 10.122.150.12, trying next server
Server:         10.122.150.12
Address:        10.122.150.12#53

** server can't find h6005v020.ad.caixa: NXDOMAIN

[root@cadnpcldlx157 p585600]# oc debug node/cadnpcldlx1180 -- chroot /host sh -c 'cat /etc/resolv.conf; getent hosts h6005v020.ad.caixa'
Starting pod/cadnpcldlx1180-debug ...
To use host binaries, run `chroot /host`
# This is /run/systemd/resolve/resolv.conf managed by man:systemd-resolved(8).
# Do not edit.
#
# This file might be symlinked as /etc/resolv.conf. If you're looking at
# /etc/resolv.conf and seeing this text, you have followed the symlink.
#
# This is a dynamic resolv.conf file for connecting local clients directly to
# all known uplink DNS servers. This file lists all configured search domains.
#
# Third party programs should typically not access this file directly, but only
# through the symlink at /etc/resolv.conf. To manage man:resolv.conf(5) in a
# different way, replace this symlink by a static file or a different symlink.
#
# See man:systemd-resolved.service(8) for details about the supported modes of
# operation for /etc/resolv.conf.

nameserver 10.121.105.1
nameserver 10.122.150.10
search produtos4.caixa
failed to watch file "/var/log/pods/openshift-image-registry_cadnpcldlx1180-debug_4460c63b-67e3-4e24-ba84-d0f73497defe/container-00/0.log": no space left on device
Removing debug pod ...
[root@cadnpcldlx157 p585600]# oc get pv -o custom-columns=NAME:.metadata.name,SERVER:.spec.nfs.server,PATH:.spec.nfs.path | grep -i h6005
ansible-producao                           h6005v020.ad.caixa                                                 /FS_ANSIBLE-PRODUCAO
automacoes-producao                        h6005v020.ad.caixa                                                 /FS_AUTOMACOES_PRODUCAO
pv-monitoracao-ceptibr                     h6005v020.ad.caixa                                                 /FS_MONITORACAO_CEPTI/grafanaprdonline
pv-registrycentralizado                    h6005v020.ad.caixa                                                 /FS_REGISTRYCENTRALIZADO
[root@cadnpcldlx157 p585600]# nslookup h6005v020
;; Got SERVFAIL reply from 10.122.150.12, trying next server
Server:         10.122.150.10
Address:        10.122.150.10#53

** server can't find h6005v020: SERVFAIL

[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]# nslookup h6005v020.corp.caixa.gov.br
Server:         10.122.150.12
Address:        10.122.150.12#53

** server can't find h6005v020.corp.caixa.gov.br: NXDOMAIN

[root@cadnpcldlx157 p585600]#



