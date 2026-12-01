
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc exec -n $NS $P -- curl -sv --connect-timeout 5 telnet://binario.caixa:443 </dev/null
* Rebuilt URL to: telnet://binario.caixa:443/
*   Trying 10.122.155.40...
* TCP_NODELAY set
* Connected to binario.caixa (10.122.155.40) port 443 (#0)
* Closing connection 0
-sh-4.2$ oc get pod -n simov-des -o wide
NAME                                                  READY     STATUS      RESTARTS   AGE       IP            NODE                       NOMINATED NODE   READINESS GATES
simov-backend-des-491-deploy                          0/1       Completed   0          188d      25.3.29.103   ceadecldlx060.nprd.caixa   <none>           <none>
simov-backend-des-492-zwcdk                           1/1       Running     0          153d      25.3.20.39    ceadecldlx048.nprd.caixa   <none>           <none>
simov-frontend-internet-des-94-deploy                 0/1       Completed   0          188d      25.3.19.108   ceadecldlx043.nprd.caixa   <none>           <none>
simov-frontend-internet-des-95-6ktws                  2/2       Running     2          188d      25.3.22.23    ceadecldlx034.nprd.caixa   <none>           <none>
simov-frontend-internet-des-95-deploy                 0/1       Completed   0          188d      25.3.22.188   ceadecldlx034.nprd.caixa   <none>           <none>
simov-frontend-intranet-des-196-deploy                0/1       Completed   0          82d       25.0.35.90    ceadecldlx070.nprd.caixa   <none>           <none>
simov-frontend-intranet-des-197-deploy                0/1       Completed   0          36d       25.1.19.87    ceadecldlx041.nprd.caixa   <none>           <none>
simov-frontend-intranet-des-197-v9v6g                 2/2       Running     0          36d       25.2.6.254    ceadecldlx020.nprd.caixa   <none>           <none>
simov-imoveiscaixa-backend-des-333-deploy             0/1       Completed   0          23h       25.2.24.19    ceadecldlx053.nprd.caixa   <none>           <none>
simov-imoveiscaixa-backend-des-334-deploy             0/1       Completed   0          22h       25.1.22.135   ceadecldlx049.nprd.caixa   <none>           <none>
simov-imoveiscaixa-backend-des-334-djgpn              1/1       Running     0          22h       25.1.2.90     ceadecldlx026.nprd.caixa   <none>           <none>
simov-imoveiscaixa-frontend-intranet-des-324-deploy   0/1       Completed   0          4h13m     25.2.33.104   ceadecldlx068.nprd.caixa   <none>           <none>
simov-imoveiscaixa-frontend-intranet-des-325-deploy   0/1       Completed   0          139m      25.3.30.196   ceadecldlx064.nprd.caixa   <none>           <none>
simov-imoveiscaixa-frontend-intranet-des-325-frrlb    2/2       Running     0          139m      25.1.21.242   ceadecldlx046.nprd.caixa   <none>           <none>
-sh-4.2$ oc exec -n simov-des <pod-backend-des> -- env | grep -E 'DB_SERVER|DB_CATALOG'
-sh: pod-backend-des: Arquivo ou diretório não encontrado
-sh-4.2$ oc exec -n simov-des <pod-backend-des> -- curl -sv --connect-timeout 5 telnet://10.116.93.230:21153 </dev/null
-sh: pod-backend-des: Arquivo ou diretório não encontrado
-sh-4.2$ oc get netnamespace simov-des -o jsonpath='{.egressIPs}{"\n"}'
[10.116.221.66]
-sh-4.2$
