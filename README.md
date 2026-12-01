embed-server --server-config=standalone-full-ha.xml
if (outcome != success) of /core-service=module-loading/:list-resource-loader-paths(module=com.oracle.ojdbc8)
    module add --name=com.oracle.ojdbc8 --resources=/tmp/src/ojdbc8-12.2.0.1.jar --dependencies=javax.api,javax.transaction.api
else
    echo module com.oracle.ojdbc8 already installed
end-if
