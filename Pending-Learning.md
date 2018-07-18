**Welcome to the pending section of academia wiki! Items listed here will be moved over time to their respective folders.**

[https://www.thomasvitale.com/https-spring-boot-ssl-certificate/](https://www.thomasvitale.com/https-spring-boot-ssl-certificate/)

### jks, keystore, certificate

Use an existing SSL certificate

`keytool -import -alias tomcat -file myCertificate.crt -keystore keystore.p12 -storepass password`

[stackoverflow - how-to-check-certificate-name-and-alias-in-keystore-files](https://stackoverflow.com/questions/12893995/how-to-check-certificate-name-and-alias-in-keystore-files)

You can run the following command to list the content of your keystore file (and alias name):

`keytool -v -list -keystore .keystore`

If you are looking for a specific alias, you can also specify it in the command:

`keytool -list -keystore .keystore -alias foo`