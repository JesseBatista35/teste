
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$ oc get events --all-namespaces --field-selector reason=FailedMount \
>   -o custom-columns=NS:.metadata.namespace,MSG:.message --no-headers \
>   | tr '\n' ' ' | grep -o '[a-z0-9-]*-[a-z]* *MountVolume[^O]*nfsctcnprd' | awk '{print $1}' | sort | uniq -c

      1 sample-des
      1 siapf-des
      1 siapo-des
      2 sicow-des
      1 sidro-tqs
      6 sigcb-des
      2 sigfa-des
      1 sigpf-des
      1 sigpf-tqs
      1 siipc-des
      1 siptn-tqs
      1 sired-des
      1 sirft-tqs
      1 sirmc-tqs
      1 sismn-tqs
      1 sivgl-des
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
-sh-4.2$
