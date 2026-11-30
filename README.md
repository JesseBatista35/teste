oc get events -A --field-selector reason=FailedMount 2>/dev/null | grep -i "nfsctcnprd" | awk '{print $1}' | sort | uniq -c
