If you want to use ShanoirTK in an environment where a proxy has to be configured,
you can try the following approach:

In all commands (.sh or .bat scripts) of ShanoirTK a variable exists called **$JAVA_OPTS**.
Use this variable on your OS and set it with the following content depending on your environment:

-Dhttp.proxyHost=10.10.10.10 -Dhttp.proxyPort=8080 -Dhttp.proxyUser=username -Dhttp.proxyPassword=password

When calling for example downloadDataset (.sh or .bat) the variable **$JAVA_OPTS** will be used
(see at the bottom of the script downloadDataset.sh: exec $JAVA $JAVA_OPTS -cp "$CP" $MAIN_CLASS "$@")