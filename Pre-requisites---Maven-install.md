# Installation steps for a windows install

_FYI: Maven requires Java. Read the pre-requisites for more information [http://maven.apache.org/guides/getting-started/windows-prerequisites.html](http://maven.apache.org/guides/getting-started/windows-prerequisites.html)_

**1. Download the latest maven version**

Download the archive at [http://maven.apache.org/download.cgi](http://maven.apache.org/download.cgi)
by choosing a **Binary zip archive** and copy it to a new folder (C:\Maven)

**2. Extract it in the same directory.**


**3. Add the following system environment variables.**

According to the Java & Maven versions those paths can change

>JAVA_HOME=C:\Program Files\Java\jdk1.8.0_121\jre 
>
>PATH=%PATH%;C:\Maven\apache-maven-3.3.9\bin

**3. Make sure everything is ok.**

From the a new command line windows, run : 
> **mvn -version**

The output should looks like the following : 
>C:\Users\username>mvn -version
>
> Apache Maven 3.3.9 (bb52d8502b132ec0a5a3f4c09453c07478323dc5; 2015-11-10T17:41:47+01:00)
>
> Maven home: C:\Maven\apache-maven-3.3.9\bin\..
>
> Java version: 1.8.0_121, vendor: Oracle Corporation
>
> Java home: C:\Program Files\Java\jdk1.8.0_121\jre
>
> Default locale: fr_FR, platform encoding: Cp1252
>
> OS name: "windows 10", version: "10.0", arch: "amd64", family: "dos"

# Installation steps for a Linux (Ubuntu) install

**1. Download the latest maven version**

> **sudo apt-get install maven**

**2. Make sure everything is ok.**

From the a new command line windows, run : 
> **mvn -version**

The output should looks like the following : 
> $ mvn -version
> 
> Apache Maven 3.3.9
> 
> Maven home: /usr/share/maven
> 
> Java version: 1.8.0_121, vendor: Oracle Corporation
> 
> Java home: /usr/lib/jvm/java-8-oracle/jre
> 
> Default locale: en_US, platform encoding: UTF-8
> 
> OS name: "linux", version: "4.4.0-31-generic", arch: "amd64", family: "unix"