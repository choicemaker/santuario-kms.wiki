Here is a rough list of development priorities.

1. [DONE] Implement basic encryption and decryption functionality as a library using Apache Santuario DOM classes and Amazon Web Services Key Management Service (AWS KMS).

1. [DONE] Implement basic command line functionality as a separate application project. See [santuario-kms-app](https://github.com/choicemaker/santuario-kms-app).

1. [DONE] Remove dependencies on the choicemaker-util library

   Copied selected classes and methods to a local package, com.choicemaker.utilcopy01, that is meant for internal use only by the `santuario-kms` and `santuario-kms-app` projects.

1. [DONE] Revise the `santuario-kms` and `santuario-kms-app` artifact versions from "1.0" to "0.1.0"

1. [DONE] Publish the `santuario-kms` and `santuario-kms-app` JAR files to ~~a public Maven repository~~ to GitHub releases
 
1. [STARTED] Integration into ChoiceMaker applications

   There are two ways to look at the benefits of this goal. First, from the standpoint of this public project, incorporating santuario-kms functionality into ChoiceMaker software helps ensure continued maintenance of this project, since ChoiceMaker products will come to depend on it. Second, from ChoiceMaker's standpoint, using the santuario-kms libraries will provide a means for encrypting sensitive data, which would add significant value to ChoiceMaker software. There are two at least two new plugins that would be valuable to add to ChoiceMaker applications:

  * [DONE] An encrypted ChoiceMaker Marked Record Pair Source (MRPS)

  * An encrypted ChoiceMaker Record Source (RS)

1. More documentation -- a never-ending opportunity!

   * High-level overview of the santuario-kms and santuario-kms-app software

   * Detailed build directions

   * Detailed installation instructions

   * Detail configuration instructions

   * Background information on XML Encryption and XML Signature, particularly on knowns ways XML Encryption can be broken

   * Background information on AWS KMS and AWS Identity and Access Management (AWS IAM)

   * Other topics as they arise...

1. Escrow key

   The GitHub libraries use just AWS KMS for secret key management. They need to add RSA escrow keys as a fall back or alternative.
 
1. Installer

   Once escrow keys are introduced, BouncyCastle libraries will need to be part of the classpath. At that point, it will be convenient to install the libraries and a Bash script that knows how to find them and add them to the class path.
 
1. STaX

   The santuario-kms libraries and applications use the DOM functionality of the Apache Santuario project. They should also offer implementations based on the streaming STaX functionality. (The streaming functionality is much more memory efficient for large documents.)
  
1. XML signing

   By publishing a public key, and signing encrypted XML with a private key, one can thwart some attacks on the encrypted data.
 
1. Non-XML encryption and signing

   One can encrypt and sign non-XML data by encoding it in Base64, wrapping it with a temporary XML document, and encrypting the temporary document.
 

***

[HOME](Home)