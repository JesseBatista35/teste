
-sh-4.2$
-sh-4.2$ cat <<'EOF' > vs-sispi-batch-resolve-pendencia-des.yaml
> apiVersion: networking.istio.io/v1beta1
> kind: VirtualService
> metadata:
>   name: vs-sispi-batch-resolve-pendencia-des
>   namespace: sispi-des
>   labels:
>     app: sispi-batch-resolve-pendencia-des
>     application: sispi-batch-resolve-pendencia-des
>     template: service-mesh-vs-release
> spec:
>   gateways:
>   - gt-sispi-batch-resolve-pendencia-des
>   hosts:
>   - '*'
>   http:
>   - route:
>     - destination:
>         host: sispi-batch-resolve-pendencia-des.sispi-des.svc.cluster.local
>         port:
>           number: 8080
> EOF
-sh-4.2$
-sh-4.2$ oc auth can-i create virtualservices -n sispi-des
yes
-sh-4.2$ oc apply -f vs-sispi-batch-resolve-pendencia-des.yaml --dry-run=server
Error: invalid argument "server" for "--dry-run" flag: strconv.ParseBool: parsing "server": invalid syntax


Usage:
  oc apply -f FILENAME [flags]

Examples:
  # Apply the configuration in pod.json to a pod.
  oc apply -f ./pod.json

  # Apply the JSON passed into stdin to a pod.
  cat pod.json | oc apply -f -

Available Commands:
  edit-last-applied Edit latest last-applied-configuration annotations of a resource/object
  set-last-applied  Set the last-applied-configuration annotation on a live object to match the contents of a file.
  view-last-applied View latest last-applied-configuration annotations of a resource/object

Options:
      --all=false: Select all resources in the namespace of the specified resource types.
      --allow-missing-template-keys=true: If true, ignore any errors in templates when a field or map key is missing in the template. Only applies to golang and jsonpath output formats.
      --cascade=true: If true, cascade the deletion of the resources managed by this resource (e.g. Pods created by a ReplicationController).  Default true.
      --dry-run=false: If true, only print the object that would be sent, without sending it.
  -f, --filename=[]: that contains the configuration to apply
      --force=false: Only used when grace-period=0. If true, immediately remove resources from API and bypass graceful deletion. Note that immediate deletion of some resources may result in inconsistency or data loss and requires confirmation.
      --grace-period=-1: Period of time in seconds given to the resource to terminate gracefully. Ignored if negative. Set to 1 for immediate shutdown. Can only be set to 0 when --force is true (force deletion).
      --include-uninitialized=false: If true, the kubectl command applies to uninitialized objects. If explicitly set to false, this flag overrides other flags that make the kubectl commands apply to uninitialized objects, e.g., "--all". Objects with empty metadata.initializers are regarded as initialized.
      --openapi-patch=true: If true, use openapi to calculate diff when the openapi presents and the resource can be found in the openapi spec. Otherwise, fall back to use baked-in types.
  -o, --output='': Output format. One of: json|yaml|name|templatefile|template|go-template|go-template-file|jsonpath|jsonpath-file.
      --overwrite=true: Automatically resolve conflicts between the modified and live configuration by using values from the modified configuration
      --prune=false: Automatically delete resource objects, including the uninitialized ones, that do not appear in the configs and are created by either apply or create --save-config. Should be used with either -l or --all.
      --prune-whitelist=[]: Overwrite the default whitelist with <group/version/kind> for --prune
      --record=false: Record current kubectl command in the resource annotation. If set to false, do not record the command. If set to true, record the command. If not set, default to updating the existing annotation value only if one already exists.
  -R, --recursive=false: Process the directory used in -f, --filename recursively. Useful when you want to manage related manifests organized within the same directory.
  -l, --selector='': Selector (label query) to filter on, supports '=', '==', and '!='.(e.g. -l key1=value1,key2=value2)
      --template='': Template string or path to template file to use when -o=go-template, -o=go-template-file. The template format is golang templates [http://golang.org/pkg/text/template/#pkg-overview].
      --timeout=0s: The length of time to wait before giving up on a delete, zero means determine a timeout from the size of the object
      --validate=false: If true, use a schema to validate the input before sending it
      --wait=false: If true, wait for resources to be gone before returning. This waits for finalizers.

Use "oc <command> --help" for more information about a given command.
Use "oc options" for a list of global command-line options (applies to all commands).

-sh-4.2$ oc apply -f vs-sispi-batch-resolve-pendencia-des.yaml
virtualservice.networking.istio.io/vs-sispi-batch-resolve-pendencia-des unchanged
-sh-4.2$
-sh-4.2$ sleep 5
-sh-4.2$ curl -ks -o /dev/null -D - https://sispi-batch-resolve-pendencia-des.apps.pixnprd4.caixa/q/health/ready | egrep -i '^HTTP|x-envoy'
HTTP/1.1 200 OK
x-envoy-upstream-service-time: 7
-sh-4.2$
