
resourcequota/quota-resources patched
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get quota quota-resources -n sineb-des
NAME              AGE       REQUEST                                    LIMIT
quota-resources   664d      cpu: 2270m/8, memory: 5Gi/9G, pods: 8/16
-sh-4.2$ oc rollout history dc/sineb-frontend-des -n sineb-des | tail -3
136             Failed          unable to create deployer pod
137             Failed          unable to create deployer pod

-sh-4.2$ oc rollout latest dc/sineb-backend-des -n sineb-des
deploymentconfig.apps.openshift.io/sineb-backend-des rolled out
-sh-4.2$ oc rollout latest dc/sineb-frontend-des -n sineb-des
deploymentconfig.apps.openshift.io/sineb-frontend-des rolled out
-sh-4.2$ oc rollout status dc/sineb-backend-des -n sineb-des
Waiting for rollout to finish: 1 old replicas are pending termination...
Waiting for rollout to finish: 1 old replicas are pending termination...
Waiting for latest deployment config spec to be observed by the controller loop...
replication controller "sineb-backend-des-227" successfully rolled out
-sh-4.2$ oc get pods -n sineb-des | grep -E 'sineb-(backend|frontend)-des'
shield-sineb-backend-des-3927037604-7f5d75fb5-gx5rq     1/1       Running       0               8d
shield-sineb-backend-des-3927037604-7f5d75fb5-jx8hk     1/1       Running       0               8d
shield-sineb-frontend-des-1139284652-848cd4956c-wjt9h   1/1       Running       0               8d
shield-sineb-frontend-des-1139284652-848cd4956c-wmvj7   1/1       Running       0               8d
sineb-backend-des-215-xbv99                             1/1       Terminating   3 (2d22h ago)   9d
sineb-backend-des-227-deploy                            0/1       Completed     0               101s
sineb-backend-des-227-wbn2h                             1/1       Running       0               97s
sineb-frontend-des-138-deploy                           0/1       Completed     0               95s
sineb-frontend-des-138-rpq2t                            2/2       Running       0               92s
-sh-4.2$
-sh-4.2$
-sh-4.2$


deu bom me ajuda a repsonde o rainier nao mandie nada pra ele ainda. repsodne ele e avisa que aojuste ffoi feit obasta rodar a reelase novamente
