oc get events --all-namespaces --field-selector reason=FailedMount \
  -o custom-columns=NS:.metadata.namespace,MSG:.message --no-headers \
  | tr '\n' ' ' | grep -o '[a-z0-9-]*-[a-z]* *MountVolume[^O]*nfsctcnprd' | awk '{print $1}' | sort | uniq -c
