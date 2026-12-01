
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]# hostname -i
10.121.105.31
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]# ^C
[root@cadnpcldlx157 p585600]# ss -lntp | grep -E ':(80|443|1936|9000)\b'
LISTEN     0      128          *:80                       *:*                   users:(("haproxy",pid=30622,fd=5))
LISTEN     0      128          *:443                      *:*                   users:(("haproxy",pid=30622,fd=7))
[root@cadnpcldlx157 p585600]# systemctl status haproxy --no-pager    # ou nginx, conforme o passo acima
● haproxy.service - HAProxy Load Balancer
   Loaded: loaded (/usr/lib/systemd/system/haproxy.service; enabled; vendor preset: disabled)
   Active: active (running) since Qua 2026-09-30 21:38:36 -03; 2 months 0 days ago
 Main PID: 22203 (haproxy-systemd)
    Tasks: 3
   Memory: 125.3M
   CGroup: /system.slice/haproxy.service
           ├─22203 /usr/sbin/haproxy-systemd-wrapper -f /etc/haproxy/haproxy.cfg -p /run/haproxy.pid
           ├─30617 /usr/sbin/haproxy -f /etc/haproxy/haproxy.cfg -p /run/haproxy.pid -Ds -sf 32419
           └─30622 /usr/sbin/haproxy -f /etc/haproxy/haproxy.cfg -p /run/haproxy.pid -Ds -sf 32419

Out 01 16:40:45 cadnpcldlx157.intra.caixa.gov.br systemd[1]: Reloaded HAProxy Load Balancer.
Out 01 16:40:45 cadnpcldlx157.intra.caixa.gov.br haproxy-systemd-wrapper[22203]: haproxy-systemd-wrapper: executing /usr/sbin/haproxy -f /etc/haproxy/haproxy.cfg -p /run/haproxy.pid ...-sf 32419
Out 01 16:40:45 cadnpcldlx157.intra.caixa.gov.br haproxy-systemd-wrapper[22203]: [WARNING] 273/164045 (30617) : config : 'option forwardfor' ignored for frontend 'http:80' as it requ...TTP mode.
Out 01 16:40:45 cadnpcldlx157.intra.caixa.gov.br haproxy-systemd-wrapper[22203]: [WARNING] 273/164045 (30617) : config : 'option forwardfor' ignored for backend 'http' as it requires HTTP mode.
Out 01 16:40:45 cadnpcldlx157.intra.caixa.gov.br haproxy-systemd-wrapper[22203]: [WARNING] 273/164045 (30617) : config : 'option forwardfor' ignored for frontend 'https:443' as it re...TTP mode.
Out 01 16:40:45 cadnpcldlx157.intra.caixa.gov.br haproxy-systemd-wrapper[22203]: [WARNING] 273/164045 (30617) : config : 'option forwardfor' ignored for backend 'https' as it requires HTTP mode.
Out 01 16:40:45 cadnpcldlx157.intra.caixa.gov.br haproxy-systemd-wrapper[22203]: [WARNING] 273/164045 (30617) : config : 'option forwardfor' ignored for frontend 'api:6443' as it req...TTP mode.
Out 01 16:40:45 cadnpcldlx157.intra.caixa.gov.br haproxy-systemd-wrapper[22203]: [WARNING] 273/164045 (30617) : config : 'option forwardfor' ignored for backend 'api' as it requires HTTP mode.
Out 01 16:40:45 cadnpcldlx157.intra.caixa.gov.br haproxy-systemd-wrapper[22203]: [WARNING] 273/164045 (30617) : config : 'option forwardfor' ignored for frontend 'api-int:22623' as i...TTP mode.
Out 01 16:40:45 cadnpcldlx157.intra.caixa.gov.br haproxy-systemd-wrapper[22203]: [WARNING] 273/164045 (30617) : config : 'option forwardfor' ignored for backend 'api-int' as it requi...TTP mode.
Hint: Some lines were ellipsized, use -l to show in full.
[root@cadnpcldlx157 p585600]# journalctl -u haproxy --since "2 hours ago" --no-pager | tail -50
-- No entries --
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]# curl -k -s https://default-route-openshift-image-registry.apps.produtos4.caixa/v2/ | head -20
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <style type="text/css">
      body {
        font-family: "Helvetica Neue", Helvetica, Arial, sans-serif;
        line-height: 1.66666667;
        font-size: 16px;
        color: #333;
        background-color: #fff;
        margin: 2em 1em;
      }
      h1 {
        font-size: 28px;
        font-weight: 400;
      }
      p {
        margin: 0 0 10px;
      }
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]# grep -nE 'frontend|backend|server|bind|check' /etc/haproxy/haproxy.cfg
39:    ssl-default-bind-ciphers PROFILE=SYSTEM
40:    ssl-default-server-ciphers PROFILE=SYSTEM
43:# common defaults that all the 'listen' and 'backend' sections will
51:    option http-server-close
59:    timeout server          300s
61:    timeout check           10s
68:#        bind *:8081
81:frontend http:80
82:        bind *:80
85:        default_backend http
87:backend http
90:        option tcp-check
91:        #server cadnpcldlx157 10.121.105.31:80 check fall 3 rise 2
92:        #server cadnpcldlx158 10.121.105.32:80 check fall 3 rise 2
93:        #server cadnpcldlx159 10.121.105.33:80 check fall 3 rise 2
94:        #server cadnpcldlx160 10.121.105.34:80 check fall 3 rise 2
95:        #server cadnpcldlx161 10.121.105.35:80 check fall 3 rise 2
96:        server cadnpcldlx162 10.121.105.36:80 check fall 3 rise 2
97:        server cadnpcldlx163 10.121.105.37:80 check fall 3 rise 2
98:        server cadnpcldlx164 10.121.105.38:80 check fall 3 rise 2
99:        #server cadnpcldlx165 10.121.105.39:80 check fall 3 rise 2
100:        #server cadnpcldlx166 10.121.105.40:80 check fall 3 rise 2
101:        #server cadnpcldlx167 10.121.105.41:80 check fall 3 rise 2
102:        #server cadnpcldlx168 10.121.105.42:80 check fall 3 rise 2
103:        #server cadnpcldlx169 10.121.105.43:80 check fall 3 rise 2
104:        #server cadnpcldlx170 10.121.105.44:80 check fall 3 rise 2
105:        #server cadnpcldlx171 10.121.105.45:80 check fall 3 rise 2
106:        #server cadnpcldlx172 10.121.105.46:80 check fall 3 rise 2
107:        #server cadnpcldlx173 10.121.105.47:80 check fall 3 rise 2
108:        #server cadnpcldlx174 10.121.105.48:80 check fall 3 rise 2
109:        #server cadnpcldlx175 10.121.105.49:80 check fall 3 rise 2
110:        #server cadnpcldlx176 10.121.105.50:80 check fall 3 rise 2
112:frontend https:443
113:        bind *:443
116:        default_backend https
118:backend https
121:        option tcp-check
122:        #server cadnpcldlx157 10.121.105.31:443 check fall 3 rise 2
123:        #server cadnpcldlx158 10.121.105.32:443 check fall 3 rise 2
124:        #server cadnpcldlx159 10.121.105.33:443 check fall 3 rise 2
125:        #server cadnpcldlx160 10.121.105.34:443 check fall 3 rise 2
126:        #server cadnpcldlx161 10.121.105.35:443 check fall 3 rise 2
127:        server cadnpcldlx162 10.121.105.36:443 check fall 3 rise 2
128:        server cadnpcldlx163 10.121.105.37:443 check fall 3 rise 2
129:        server cadnpcldlx164 10.121.105.38:443 check fall 3 rise 2
130:        #server cadnpcldlx165 10.121.105.39:443 check fall 3 rise 2
131:        #server cadnpcldlx166 10.121.105.40:443 check fall 3 rise 2
132:        #server cadnpcldlx167 10.121.105.41:443 check fall 3 rise 2
133:        #server cadnpcldlx168 10.121.105.42:443 check fall 3 rise 2
134:        #server cadnpcldlx169 10.121.105.43:443 check fall 3 rise 2
135:        #server cadnpcldlx170 10.121.105.44:443 check fall 3 rise 2
136:        #server cadnpcldlx171 10.121.105.45:443 check fall 3 rise 2
137:        #server cadnpcldlx172 10.121.105.46:443 check fall 3 rise 2
138:        #server cadnpcldlx173 10.121.105.47:443 check fall 3 rise 2
139:        #server cadnpcldlx174 10.121.105.48:443 check fall 3 rise 2
140:        #server cadnpcldlx175 10.121.105.49:443 check fall 3 rise 2
141:        #server cadnpcldlx176 10.121.105.50:443 check fall 3 rise 2
143:frontend api:6443
144:        bind *:6443
147:        default_backend api
149:backend api
152:        option tcp-check
153:#        server bootstrap 10.121.105.32:6443 check fall 3 rise 2
154:        server cadnpcldlx159 10.121.105.33:6443 check fall 3 rise 2
155:        server cadnpcldlx160 10.121.105.34:6443 check fall 3 rise 2
156:        server cadnpcldlx161 10.121.105.35:6443 check fall 3 rise 2
158:frontend api-int:22623
159:        bind *:22623
162:        default_backend api-int
164:backend api-int
167:        option tcp-check
168:#        server bootstrap 10.121.105.32:22623 check fall 3 rise 2
169:        server cadnpcldlx159 10.121.105.33:22623 check fall 3 rise 2
170:        server cadnpcldlx160 10.121.105.34:22623 check fall 3 rise 2
171:        server cadnpcldlx161 10.121.105.35:22623 check fall 3 rise 2
[root@cadnpcldlx157 p585600]# echo "show stat" | socat stdio /var/lib/haproxy/stats | cut -d, -f1,2,18,19 | column -s, -t
bash: socat: comando não encontrado
[root@cadnpcldlx157 p585600]# curl -k -s -o /dev/null -w "%{http_code}\n" --resolve default-route-openshift-image-registry.apps.produtos4.caixa:443:<IP_NO_INFRA> https://default-route-openshift-image-registry.apps.produtos4.caixa/v2/
bash: IP_NO_INFRA: Arquivo ou diretório não encontrado
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]#
[root@cadnpcldlx157 p585600]# oc get co image-registry ingress
NAME             VERSION                          AVAILABLE   PROGRESSING   DEGRADED   SINCE   MESSAGE
image-registry   4.10.0-0.okd-2022-07-09-073606   True        False         True       126d    Degraded: The registry configuration is set to unmanaged mode...
ingress          4.10.0-0.okd-2022-07-09-073606   True        False         False      19d
[root@cadnpcldlx157 p585600]# oc get pods -n openshift-image-registry -o wide
NAME                                              READY   STATUS              RESTARTS   AGE     IP               NODE             NOMINATED NODE   READINESS GATES
cluster-image-registry-operator-556f8d794-rw7m5   1/1     Running             0          19d     25.0.1.17        cadnpcldlx159    <none>           <none>
image-registry-b65fc846d-zz6rl                    0/1     ContainerCreating   0          5m16s   <none>           cadnpcldlx1180   <none>           <none>
node-ca-22lgq                                     1/1     Running             0          19d     10.121.105.50    cadnpcldlx176    <none>           <none>
node-ca-2l8bm                                     1/1     Running             0          19d     10.121.105.47    cadnpcldlx173    <none>           <none>
node-ca-2lqlq                                     1/1     Running             0          19d     10.121.105.60    cadnpcldlx186    <none>           <none>
node-ca-2sjnx                                     1/1     Running             0          19d     10.121.105.66    cadnpcldlx202    <none>           <none>
node-ca-45nm7                                     1/1     Running             0          19d     10.121.105.63    cadnpcldlx189    <none>           <none>
node-ca-4c68v                                     1/1     Running             0          19d     10.121.105.45    cadnpcldlx171    <none>           <none>
node-ca-5kzct                                     1/1     Running             1          19d     10.121.105.72    cadnpcldlx1156   <none>           <none>
node-ca-5s8jm                                     1/1     Running             0          19d     10.121.105.75    cadnpcldlx1159   <none>           <none>
node-ca-67747                                     1/1     Running             0          19d     10.121.105.51    cadnpcldlx177    <none>           <none>
node-ca-6dhwt                                     1/1     Running             0          19d     10.121.105.67    cadnpcldlx1151   <none>           <none>
node-ca-6lr6b                                     1/1     Running             0          19d     10.121.105.83    cadnpcldlx1167   <none>           <none>
node-ca-7d6k7                                     1/1     Running             0          19d     10.121.105.85    cadnpcldlx1169   <none>           <none>
node-ca-7lb8v                                     1/1     Running             0          19d     10.121.105.64    cadnpcldlx200    <none>           <none>
node-ca-8sb9d                                     1/1     Running             0          19d     10.121.105.54    cadnpcldlx180    <none>           <none>
node-ca-97gbt                                     1/1     Running             0          19d     10.121.105.79    cadnpcldlx1163   <none>           <none>
node-ca-9d8rp                                     1/1     Running             0          19d     10.121.105.99    cadnpcldlx1184   <none>           <none>
node-ca-9grc7                                     1/1     Running             0          19d     10.121.105.59    cadnpcldlx185    <none>           <none>
node-ca-9l768                                     1/1     Running             0          19d     10.121.105.89    cadnpcldlx1173   <none>           <none>
node-ca-9m274                                     1/1     Running             0          19d     10.121.105.35    cadnpcldlx161    <none>           <none>
node-ca-bqccd                                     1/1     Running             0          19d     10.121.105.53    cadnpcldlx179    <none>           <none>
node-ca-chmbj                                     1/1     Running             0          19d     10.121.105.97    cadnpcldlx1182   <none>           <none>
node-ca-d97kt                                     1/1     Running             0          19d     10.121.105.78    cadnpcldlx1162   <none>           <none>
node-ca-dj8tx                                     1/1     Running             1          19d     10.121.105.74    cadnpcldlx1158   <none>           <none>
node-ca-dkts2                                     1/1     Running             0          19d     10.121.105.76    cadnpcldlx1160   <none>           <none>
node-ca-f9249                                     1/1     Running             0          19d     10.121.105.92    cadnpcldlx1176   <none>           <none>
node-ca-gll57                                     1/1     Running             0          19d     10.121.105.58    cadnpcldlx184    <none>           <none>
node-ca-gtkj6                                     1/1     Running             0          19d     10.121.105.94    cadnpcldlx1178   <none>           <none>
node-ca-hwx6j                                     1/1     Running             0          19d     10.121.105.33    cadnpcldlx159    <none>           <none>
node-ca-jf657                                     1/1     Running             0          19d     10.121.105.84    cadnpcldlx1168   <none>           <none>
node-ca-jl8pm                                     1/1     Running             0          19d     10.121.105.68    cadnpcldlx1152   <none>           <none>
node-ca-jwfxd                                     1/1     Running             0          19d     10.121.105.61    cadnpcldlx187    <none>           <none>
node-ca-k5p2t                                     1/1     Running             1          19d     10.121.105.87    cadnpcldlx1171   <none>           <none>
node-ca-kcps7                                     1/1     Running             0          19d     10.121.105.93    cadnpcldlx1177   <none>           <none>
node-ca-khzkf                                     1/1     Running             1          19d     10.121.105.43    cadnpcldlx169    <none>           <none>
node-ca-kn666                                     1/1     Running             0          19d     10.121.105.38    cadnpcldlx164    <none>           <none>
node-ca-knzpf                                     1/1     Running             0          19d     10.121.105.88    cadnpcldlx1172   <none>           <none>
node-ca-kpj5w                                     1/1     Running             0          19d     10.121.105.82    cadnpcldlx1166   <none>           <none>
node-ca-lc5vk                                     1/1     Running             0          19d     10.121.105.70    cadnpcldlx1154   <none>           <none>
node-ca-llkb9                                     1/1     Running             0          19d     10.121.105.98    cadnpcldlx1183   <none>           <none>
node-ca-lp4fr                                     1/1     Running             0          19d     10.121.105.62    cadnpcldlx188    <none>           <none>
node-ca-nlmn9                                     1/1     Running             0          19d     10.121.105.40    cadnpcldlx166    <none>           <none>
node-ca-pbk5r                                     1/1     Running             0          19d     10.121.105.71    cadnpcldlx1155   <none>           <none>
node-ca-pslk5                                     1/1     Running             0          19d     10.121.105.41    cadnpcldlx167    <none>           <none>
node-ca-q2xk8                                     1/1     Running             0          19d     10.121.105.37    cadnpcldlx163    <none>           <none>
node-ca-q4qfv                                     1/1     Running             0          19d     10.121.105.42    cadnpcldlx168    <none>           <none>
node-ca-qpddf                                     1/1     Running             0          19d     10.121.105.36    cadnpcldlx162    <none>           <none>
node-ca-qsd92                                     1/1     Running             0          19d     10.121.105.65    cadnpcldlx201    <none>           <none>
node-ca-qsx8m                                     1/1     Running             0          19d     10.121.105.49    cadnpcldlx175    <none>           <none>
node-ca-s6l8c                                     1/1     Running             1          19d     10.121.105.39    cadnpcldlx165    <none>           <none>
node-ca-s6vbg                                     1/1     Running             0          19d     10.121.105.56    cadnpcldlx182    <none>           <none>
node-ca-sd2kp                                     1/1     Running             0          19d     10.121.105.48    cadnpcldlx174    <none>           <none>
node-ca-swfjt                                     1/1     Running             0          19d     10.121.105.86    cadnpcldlx1170   <none>           <none>
node-ca-th5nr                                     1/1     Running             0          19d     10.121.105.96    cadnpcldlx1181   <none>           <none>
node-ca-v7mcp                                     1/1     Running             1          19d     10.121.105.69    cadnpcldlx1153   <none>           <none>
node-ca-vckbp                                     1/1     Running             0          19d     10.121.105.52    cadnpcldlx178    <none>           <none>
node-ca-vftd5                                     1/1     Running             0          19d     10.121.105.90    cadnpcldlx1174   <none>           <none>
node-ca-vm4qv                                     1/1     Running             0          19d     10.121.105.81    cadnpcldlx1165   <none>           <none>
node-ca-vv9z6                                     1/1     Running             0          19d     10.121.105.46    cadnpcldlx172    <none>           <none>
node-ca-wpvd4                                     1/1     Running             0          19d     10.121.105.80    cadnpcldlx1164   <none>           <none>
node-ca-wqmvh                                     1/1     Running             0          19d     10.121.105.73    cadnpcldlx1157   <none>           <none>
node-ca-wtnrm                                     1/1     Running             0          19d     10.121.105.100   cadnpcldlx1185   <none>           <none>
node-ca-wv98t                                     1/1     Running             0          19d     10.121.105.77    cadnpcldlx1161   <none>           <none>
node-ca-wvnbz                                     1/1     Running             0          19d     10.121.105.34    cadnpcldlx160    <none>           <none>
node-ca-x2fsb                                     1/1     Running             0          19d     10.121.105.91    cadnpcldlx1175   <none>           <none>
node-ca-xzwjw                                     1/1     Running             0          19d     10.121.105.55    cadnpcldlx181    <none>           <none>
node-ca-zhdsb                                     1/1     Running             0          19d     10.121.105.95    cadnpcldlx1180   <none>           <none>
node-ca-zrr85                                     1/1     Running             0          19d     10.121.105.57    cadnpcldlx183    <none>           <none>
sleep-8548cb7c5d-7m8q9                            0/1     Pending             0          19d     <none>           <none>           <none>           <none>
[root@cadnpcldlx157 p585600]# oc get pods -n openshift-ingress -o wide
NAME                              READY   STATUS    RESTARTS   AGE   IP              NODE            NOMINATED NODE   READINESS GATES
router-default-865cfcdbcb-hkj58   1/1     Running   0          19d   10.121.105.37   cadnpcldlx163   <none>           <none>
router-default-865cfcdbcb-p496b   1/1     Running   0          19d   10.121.105.36   cadnpcldlx162   <none>           <none>
router-default-865cfcdbcb-plmnr   1/1     Running   0          19d   10.121.105.38   cadnpcldlx164   <none>           <none>
[root@cadnpcldlx157 p585600]# oc get route default-route -n openshift-image-registry
NAME            HOST/PORT                                                     PATH   SERVICES         PORT    TERMINATION   WILDCARD
default-route   default-route-openshift-image-registry.apps.produtos4.caixa          image-registry   <all>   reencrypt     None
[root@cadnpcldlx157 p585600]# oc get endpoints image-registry -n openshift-image-registry
NAME             ENDPOINTS   AGE
image-registry   <none>      3y194d
[root@cadnpcldlx157 p585600]# oc logs -n openshift-image-registry deploy/image-registry --tail=50
Error from server (BadRequest): container "registry" in pod "image-registry-b65fc846d-zz6rl" is waiting to start: ContainerCreating
[root@cadnpcldlx157 p585600]#
