If you want to use ShanoirTK in an environment where a proxy has to be configured,
you can try the following approach:

In all commands (.sh or .bat scripts) of ShanoirTK a variable exists called **$JAVA_OPTS**.
Use this variable on your OS and set it with the following content depending on your environment:

-Dhttps.proxyHost=10.10.10.10 -Dhttps.proxyPort=8080 -Dhttps.proxyUser=username -Dhttps.proxyPassword=password

When calling for example downloadDataset (.sh or .bat) the variable **$JAVA_OPTS** will be used
(see at the bottom of the script downloadDataset.sh: exec $JAVA $JAVA_OPTS -cp "$CP" $MAIN_CLASS "$@")

Alternatively you can modify individually each script, e.g. **downloadDataset.bat**:
 
L80         set CP=%CP%;%SHANOIR_TK_HOME%\lib\%MAIN_JAR%

L81

L82         set JAVA_OPTS=%JAVA_OPTS% -Dhttps.proxyHost=proxy

L83         set JAVA_OPTS=%JAVA_OPTS% -Dhttps.proxyPort=port

L84         set JAVA_OPTS=%JAVA_OPTS% -Dhttps.proxyUser=login_proxy

L85         set JAVA_OPTS=%JAVA_OPTS% -Dhttps.proxyPassword=password_proxy

L86

L87         "%JAVA%" %JAVA_OPTS% -cp "%CP%" %MAIN_CLASS% %ARGS%