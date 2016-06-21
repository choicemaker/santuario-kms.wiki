Quickstart:

1. Download or build the [santuario-kms-app](https://github.com/choicemaker/santuario-kms-app) JAR file

   Downloading is problematic right now, but fixing it is on the [Roadmap](Roadmap). There are no public downloads available for the `santuario-kms` or `santuario-kms-app` projects. This is will be fixed by submitting a deployment request to a public maven respository.

   This item will be updated as the build and download issues are addressed. (Last update on 2016-06-21.)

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
