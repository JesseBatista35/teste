
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc rollout history dc/sineb-backend-des -n sineb-des | tail -5
223             Failed          unable to create deployer pod
224             Failed          unable to create deployer pod
225             Failed          unable to create deployer pod
226             Failed          unable to create deployer pod

-sh-4.2$ oc get events -n sineb-des --sort-by=.lastTimestamp | grep -i quota
2h          2h           1         sineb-backend-des.18f347c4494a2941              DeploymentConfig               Warning   FailedRetry         deployer-controller           Stop retrying: couldn't create deployer pod for "sineb-des/sineb-backend-des-225": pods "sineb-backend-des-225-deploy" is forbidden: exceeded quota: quota-resources, requested: pods=1, used: pods=8, limited: pods=8
2h          2h           32        sineb-backend-des.18f347a0824aff91              DeploymentConfig               Warning   FailedCreate        deployer-controller           Error creating deployer pod: pods "sineb-backend-des-225-deploy" is forbidden: exceeded quota: quota-resources, requested: pods=1, used: pods=8, limited: pods=8
1h          1h           17        sineb-backend-des.18f34c7883683776              DeploymentConfig               Warning   FailedCreate        deployer-controller           Error creating deployer pod: pods "sineb-backend-des-226-deploy" is forbidden: exceeded quota: quota-resources, requested: pods=1, used: pods=8, limited: pods=8
-sh-4.2$ oc patch quota quota-resources -n sineb-des --type=merge -p '{"spec":{"hard":{"pods":"1
>
>
