-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get pods -n sineb-des -o wide
NAME                                                    READY     STATUS      RESTARTS        AGE       IP            NODE                       NOMINATED NODE   READINESS GATES
shield-sineb-backend-des-3927037604-7f5d75fb5-gx5rq     1/1       Running     0               8d        25.1.37.114   ceadecldlx077.nprd.caixa   <none>           <none>
shield-sineb-backend-des-3927037604-7f5d75fb5-jx8hk     1/1       Running     0               8d        25.2.34.143   ceadecldlx075.nprd.caixa   <none>           <none>
shield-sineb-frontend-des-1139284652-848cd4956c-wjt9h   1/1       Running     0               8d        25.1.37.112   ceadecldlx077.nprd.caixa   <none>           <none>
shield-sineb-frontend-des-1139284652-848cd4956c-wmvj7   1/1       Running     0               8d        25.0.18.123   ceadecldlx040.nprd.caixa   <none>           <none>
sineb-backend-des-214-deploy                            0/1       Completed   0               19d       25.1.37.232   ceadecldlx077.nprd.caixa   <none>           <none>
sineb-backend-des-215-deploy                            0/1       Completed   0               9d        25.1.44.104   ceadecldlx062.nprd.caixa   <none>           <none>
sineb-backend-des-215-xbv99                             1/1       Running     3 (2d21h ago)   9d        25.3.42.122   ceadecldlx086.nprd.caixa   <none>           <none>
sineb-backend-quarkus-des-40-deploy                     0/1       Completed   0               153d      25.2.6.16     ceadecldlx020.nprd.caixa   <none>           <none>
sineb-backend-quarkus-des-41-78czr                      1/1       Running     0               150d      25.0.36.79    ceadecldlx076.nprd.caixa   <none>           <none>
sineb-backend-quarkus-des-41-deploy                     0/1       Completed   0               150d      25.0.36.78    ceadecldlx076.nprd.caixa   <none>           <none>
sineb-frontend-des-126-deploy                           0/1       Completed   0               19d       25.1.28.231   ceadecldlx061.nprd.caixa   <none>           <none>
sineb-frontend-des-127-8xmft                            2/2       Running     0               8d        25.3.9.248    ceadecldlx021.nprd.caixa   <none>           <none>
sineb-frontend-des-127-deploy                           0/1       Completed   0               8d        25.1.37.113   ceadecldlx077.nprd.caixa   <none>           <none>
sineb-microfrontend-des-64-deploy                       0/1       Completed   0               237d      25.2.27.142   ceadecldlx056.nprd.caixa   <none>           <none>
sineb-microfrontend-des-65-deploy                       0/1       Completed   0               161d      25.0.30.38    ceadecldlx065.nprd.caixa   <none>           <none>
sineb-microfrontend-des-65-g9b6t                        2/2       Running     0               161d      25.1.14.82    ceadecldlx033.nprd.caixa   <none>           <none>
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get rs -n sineb-des
NAME                                              DESIRED   CURRENT   READY     AGE
shield-sineb-backend-des-3927037604-7f5d75fb5     2         2         2         8d
shield-sineb-frontend-des-1139284652-848cd4956c   2         2         2         8d
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get dc,deploy -n sineb-des
NAME                                                           REVISION   DESIRED   CURRENT   TRIGGERED BY
deploymentconfig.apps.openshift.io/sineb-api-des               1          0         0
deploymentconfig.apps.openshift.io/sineb-backend-des           226        1         0
deploymentconfig.apps.openshift.io/sineb-backend-quarkus-des   41         1         1
deploymentconfig.apps.openshift.io/sineb-frontend-des          137        1         0
deploymentconfig.apps.openshift.io/sineb-microfrontend-des     65         1         1
deploymentconfig.apps.openshift.io/teste-quarkus               1          1         0         config

NAME                                                   READY     UP-TO-DATE   AVAILABLE   AGE
deployment.apps/shield-sineb-backend-des-3927037604    2/2       2            2           8d
deployment.apps/shield-sineb-frontend-des-1139284652   2/2       2            2           8d
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get quota quota-resources -n sineb-des -o yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  creationTimestamp: 2025-02-24T19:22:04Z
  managedFields:
  - apiVersion: v1
    fieldsType: FieldsV1
    fieldsV1:
      f:status:
        f:hard:
          .: {}
          f:cpu: {}
          f:memory: {}
          f:pods: {}
    manager: cluster-policy-controller
    operation: Update
    subresource: status
    time: 2025-02-24T19:22:04Z
  - apiVersion: v1
    fieldsType: FieldsV1
    fieldsV1:
      f:spec:
        f:hard:
          .: {}
          f:cpu: {}
          f:memory: {}
          f:pods: {}
    manager: oc
    operation: Update
    time: 2025-02-24T19:22:04Z
  - apiVersion: v1
    fieldsType: FieldsV1
    fieldsV1:
      f:status:
        f:used: {}
    manager: kube-controller-manager
    operation: Update
    subresource: status
    time: 2026-12-12T17:14:01Z
  - apiVersion: v1
    fieldsType: FieldsV1
    fieldsV1:
      f:status:
        f:used:
          f:cpu: {}
          f:memory: {}
          f:pods: {}
    manager: kube-apiserver
    operation: Update
    subresource: status
    time: 2026-12-12T17:14:02Z
  name: quota-resources
  namespace: sineb-des
  resourceVersion: "2380810555"
  uid: c0c3da33-fc82-49a7-adfd-92bad13589a5
spec:
  hard:
    cpu: "8"
    memory: 9G
    pods: "8"
status:
  hard:
    cpu: "8"
    memory: 9G
    pods: "8"
  used:
    cpu: 2270m
    memory: 5Gi
    pods: "8"
-sh-4.2$
