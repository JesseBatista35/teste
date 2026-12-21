
-sh-4.2$ oc get node ceadecldlx038.nprd.caixa -o wide
NAME                       STATUS    ROLES     AGE       VERSION           INTERNAL-IP     EXTERNAL-IP   OS-IMAGE                        KERNEL-VERSION           CONTAINER-RUNTIME
ceadecldlx038.nprd.caixa   Ready     worker    3y35d     v1.25.8+27e744f   10.116.208.58   <none>        Fedora CoreOS 37.20230322.3.0   6.1.18-200.fc37.x86_64   cri-o://1.25.1
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get hostsubnet | grep -E "NAME|10.116.220.69"
NAME                       HOST                       HOST IP          SUBNET         EGRESS CIDRS          EGRESS IPS
ceadecldlx037.nprd.caixa   ceadecldlx037.nprd.caixa   10.116.208.57    25.1.16.0/23   ["10.116.192.0/19"]   ["10.116.220.91","10.116.220.161","10.116.209.131","10.116.221.246","10.116.220.94","10.116.220.69","10.116.220.54","10.116.220.217","10.116.221.93","10.116.220.93"]
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get hostsubnet ceadecldlx038.nprd.caixa
NAME                       HOST                       HOST IP         SUBNET         EGRESS CIDRS          EGRESS IPS
ceadecldlx038.nprd.caixa   ceadecldlx038.nprd.caixa   10.116.208.58   25.2.16.0/23   ["10.116.192.0/19"]   ["10.116.209.107","10.116.222.188","10.116.222.214","10.116.209.57","10.116.220.192","10.116.220.114","10.116.221.233","10.116.221.35","10.116.221.13","10.116.221.82"]
-sh-4.2$
