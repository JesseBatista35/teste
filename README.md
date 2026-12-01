
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get events -n sitch-des | grep -i -E "pull|image|tqtj6"
2m51s       Normal    Pulled                        pod/sitch-jsf-backend-des-132-deploy              Container image "quay.io/openshift/okd-content@sha256:0c49a1e144b537b9c69339d504287fe5c6974ffe69a3212345a5608c06db8a18" already present on machine
2m49s       Normal    Scheduled                     pod/sitch-jsf-backend-des-132-tqtj6               Successfully assigned sitch-des/sitch-jsf-backend-des-132-tqtj6 to ceadecldlx019.nprd.caixa
2m47s       Normal    AddedInterface                pod/sitch-jsf-backend-des-132-tqtj6               Add eth0 [25.3.7.195/23] from openshift-sdn
84s         Normal    Pulling                       pod/sitch-jsf-backend-des-132-tqtj6               Pulling image "default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/sitch-jsf-backend:1.0.0.0"
84s         Warning   Failed                        pod/sitch-jsf-backend-des-132-tqtj6               Failed to pull image "default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/sitch-jsf-backend:1.0.0.0": rpc error: code = Unknown desc = pinging container registry default-route-openshift-image-registry.apps.produtos4.caixa: invalid status code from registry 503 (Service Unavailable)
84s         Warning   Failed                        pod/sitch-jsf-backend-des-132-tqtj6               Error: ErrImagePull
70s         Normal    BackOff                       pod/sitch-jsf-backend-des-132-tqtj6               Back-off pulling image "default-route-openshift-image-registry.apps.produtos4.caixa/build-images-ads/sitch-jsf-backend:1.0.0.0"
70s         Warning   Failed                        pod/sitch-jsf-backend-des-132-tqtj6               Error: ImagePullBackOff
2m50s       Normal    SuccessfulCreate              replicationcontroller/sitch-jsf-backend-des-132   Created pod: sitch-jsf-backend-des-132-tqtj6
64s         Normal    SuccessfulDelete              replicationcontroller/sitch-jsf-backend-des-132   Deleted pod: sitch-jsf-backend-des-132-tqtj6
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
