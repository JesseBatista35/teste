

[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]#

[root@cadnpcldlx157 p585600]#

[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]# oc debug node/cadnpcldlx1161 -- chroot /host grep h6005 /proc/mounts
Starting pod/cadnpcldlx1161-debug ...
To use host binaries, run `chroot /host`

Removing debug pod ...
[root@cadnpcldlx157 p585600]# oc debug node/cadnpcldlx171 -- chroot /host grep h6005 /proc/mounts
Starting pod/cadnpcldlx171-debug ...
To use host binaries, run `chroot /host`
h6005v020.ad.caixa:/FS_MONITORACAO_CEPTI/grafanaprdonline /var/lib/kubelet/pods/aa56e4a5-3cb2-452e-8cc9-e084df86fc68/volumes/kubernetes.io~nfs/pv-monitoracao-ceptibr nfs4 rw,relatime,vers=4.1,rsize=262144,wsize=262144,namlen=255,hard,proto=tcp,timeo=600,retrans=2,sec=sys,clientaddr=10.122.36.212,local_lock=none,addr=10.122.39.140 0 0

Removing debug pod ...
[root@cadnpcldlx157 p585600]# nslookup 10.122.39.140
** server can't find 140.39.122.10.in-addr.arpa.: NXDOMAIN

[root@cadnpcldlx157 p585600]# oc debug node/cadnpcldlx171 -- chroot /host sh -c 'mkdir -p /tmp/t && mount -t nfs -o vers=4.1 10.122.39.140:/FS_REGISTRYCENTRALIZADO /tmp/t && ls /tmp/t | head && umount /tmp/t'
Starting pod/cadnpcldlx171-debug ...
To use host binaries, run `chroot /host`
a
b
c
d
docker
nohup.out
z

Removing debug pod ...
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]#
