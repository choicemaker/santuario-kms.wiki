Quickstart:

1. Download or build the [santuario-kms-app](https://github.com/choicemaker/santuario-kms-app) JAR file

   Both download and building are problematic right now, but should be fixed shortly. (Famous last words...)

   Building requires building first the `choicemaker-util` project, then the `santuario-kms` project, and finally the `santuario-kms-app` project. However, the code for the [choicemaker-util project](choicemaker-util project) is not yet publicly available. The dependency on the choicemaker-util project will be removed by copying over a small number of classes and methods from that library to the `santuario-kms` project.

   There are no public downloads available for the `choicemaker-util`, `santuario-kms` or `santuario-kms-app` projects. This is will be fixed by submitting a deployment request to a public maven resposittory.

   This item will be updated as the build and download issues are addressed. (Item last updated 2016-06-21.)

2. Create a managed AWS user

3. Create a managed AWS key

4. Create a santuario-kms.properties file

   ```
   aws.user.accessKey=<access key>
   aws.user.secretKey=<secret key>
   aws.kms.masterKey=<master key id>

   # Optional
   #aws.kms.endpoint=<AWS KMS end point>
   #escrow.rsa.key=<rsa PKC#8 key file>
   ```

5. Encrypt an XML file

   ```bash
   java -jar santuario-kms-app.jar encrypt \
        -p santuario-kms.properties plaintext.xml > encrypted.xml
   ```

6. Decrypt an XML file

   ```bash
   java -jar santuario-kms-app.jar decrypt \
        -p santuario-kms.properties encrypted.xml > plaintext.xml 
   ```


***

[HOME](Home)
