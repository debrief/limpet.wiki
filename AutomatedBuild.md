
Ian needed this in his .bashrc to give the Static Code Analysis tools enough RAM to do their job:

    export MAVEN_OPTS="-Xmx1024M -Xms256M -XX:PermSize=128M -XX:MaxPermSize=256M"


Here are the command line steps to perform a Maven build:

    cd info.limpet.targetplatforms
    mvn clean install
    cd ..
    mvn clean verify site -U -B -fae

There *may* be a simpler instruction to just produce the code coverage report and static code analysis.