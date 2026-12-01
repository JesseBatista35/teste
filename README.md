embed-server --server-config=standalone-full-ha.xml
if (outcome != success) of /core-service=module-loading/:list-resource-loader-paths(module=com.ibm.mq)
    module add --name=com.ibm.mq --resources=/tmp/src/wmq.jmsra-9.4.1.0.rar
else 
    echo module com.ibm.mq already installed
end-if
