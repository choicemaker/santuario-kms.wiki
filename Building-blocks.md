The W3 Consortium has published several specifications for encrypting and signing XML data (see the [References](References).). The most recent of these are:

* XML Encryption, also known as XML-Enc, is a specification published first as version 1.0 in 2002 and then updated as version 1.1 in 2013.
 
* XML Signature, also called XMLDSig, XML-DSig,  or XML-Sig, is a specification published first in 2002 and then updated in 2008.

The Apache Santuario library is a Java implementation of these specifications.

Amazon Web Services Key Management Service (AWS KMS) is a cloud-based service that manages master encryption keys. Amazon Encryption SDK is a toolkit for encrypting clear text using keys such as RSA keys created by OpenSSL or keys provided by AWS KMS.

The `santuario-kms` uses the Apache Santuario library for XML Encryption, and will eventually use it for XML signing. The `santuario-kms` uses the Amazon Encryption SDK encrypting session keys using master keys created with OpenSSL or AWS KMS.


***

[HOME](Home)