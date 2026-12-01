oc rsh -n simov-tqs <pod-backend> bash -c 'timeout 5 bash -c "</dev/tcp/10.116.29.201/31153" && echo OK || echo BLOQUEADO'
