# Windows :

* Update on Java 8, download latest version
    - Go to Oracle website and download Java SE
    - Java SE Development Kit 8 Downloads
    - Do the installation
    - Mac OS X: check existing versions on the machine:
        - /usr/libexec/java_home -X and see XML output
        - found in /Library/Java/JavaVirtualMachines/jdk1.8.0_92.jdk/Contents/Home

# Linux (Ubuntu) :

> $ sudo add-apt-repository ppa:webupd8team/java
> 
> $ sudo apt-get update
> 
> $ sudo apt-get install oracle-java8-installer

Make sure Java is properly installed by running java -version from the command line

> $ java -version
> 
> java version "1.8.0_121"
> 
> Java(TM) SE Runtime Environment (build 1.8.0_121-b13)
>
> Java HotSpot(TM) 64-Bit Server VM (build 25.121-b13, mixed mode)
