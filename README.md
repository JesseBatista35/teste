oc get secret sideo-backend-des3-des -n sideo-des -o jsonpath='{.data.SIDEO_CLIENT_SECRET}' | base64 -d; echo
