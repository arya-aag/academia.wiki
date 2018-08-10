**Welcome to the pending section of academia wiki! Items listed here will be moved over time to their respective folders.**

### jks, keystore, certificate

[https://www.thomasvitale.com/https-spring-boot-ssl-certificate/](https://www.thomasvitale.com/https-spring-boot-ssl-certificate/)

Use an existing SSL certificate

`keytool -import -alias tomcat -file myCertificate.crt -keystore keystore.p12 -storepass password`

[stackoverflow - how-to-check-certificate-name-and-alias-in-keystore-files](https://stackoverflow.com/questions/12893995/how-to-check-certificate-name-and-alias-in-keystore-files)

You can run the following command to list the content of your keystore file (and alias name):

`keytool -v -list -keystore .keystore`

If you are looking for a specific alias, you can also specify it in the command:

`keytool -list -keystore .keystore -alias foo`

### angular, audit, build size, budget

[Medium: How Did Angular CLI Budgets Save My Day And How They Can Save Yours](https://medium.com/@tomastrajan/how-did-angular-cli-budgets-save-my-day-and-how-they-can-save-yours-300d534aae7a)

### git, blame, number of lines per developer

`git log --shortstat --pretty="%cE" | sed 's/\(.*\)@.*/\1/' | grep -v "^$" | awk 'BEGIN { line=""; } !/^ / { if (line=="" || !match(line, $0)) {line = $0 "," line }} /^ / { print line " # " $0; line=""}' | sort | sed -E 's/# //;s/ files? changed,//;s/([0-9]+) ([0-9]+ deletion)/\1 0 insertions\(+\), \2/;s/\(\+\)$/\(\+\), 0 deletions\(-\)/;s/insertions?\(\+\), //;s/ deletions?\(-\)//' | awk 'BEGIN {name=""; files=0; insertions=0; deletions=0;} {if ($1 != name && name != "") { print name ": " files " files changed, " insertions " insertions(+), " deletions " deletions(-), " insertions-deletions " net"; files=0; insertions=0; deletions=0; name=$1; } name=$1; files+=$2; insertions+=$3; deletions+=$4} END {print name ": " files " files changed, " insertions " insertions(+), " deletions " deletions(-), " insertions-deletions " net";}'`

[StackOverflow answer link](https://stackoverflow.com/questions/1265040/how-to-count-total-lines-changed-by-a-specific-author-in-a-git-repository/20414465#20414465)

### java, run jar on specific port, cmd

_Note: need to research if this is the same command across different terminals and OS's_

`java -Dserver.port=8888 -jar myApplication.jar`

### javascript, console

list of several other things that can be done in js console other can _log info warn error etc_

[freecodecamp - How you can improve your workflow using the JavaScript](https://medium.freecodecamp.org/how-you-can-improve-your-workflow-using-the-javascript-console-bdd7823a9472?gi=3744bacac30e)

### java, maven, add custom external JAR into maven project as dependency

* install the JARs into your local maven repository using:

  `mvn install:install-file -Dfile=non-maven-proj.jar -DgroupId=some.group -DartifactId=non-maven-proj -Dversion=1 -Dpackaging=jar -DgeneratePom=true`

* Copy the entire directory structure from your local repository to your in-project repository and include it in your pom.xml like:

  ``` xml
  <repository>
    <id>in-project</id>
    <name>In Project Repo</name>
    <url>file://${project.basedir}/lib</url>
  </repository>
  ```

* Include it like a normal dependency