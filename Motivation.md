Applications must sometimes deal with sensitive data that needs to be protected from unauthorized access. This issue arises not just when an application is deployed to end users, but it can also arise during application development, because sensitive data is sometimes needed for realistic testing of an application.

Some important steps for protecting sensitive data are:

1. Limit the amount of sensitive data that is used.
 
2. Work with sensitive data only in secure environments behind firewalls, etc.
 
3. Work with sensitive data only on encrypted volumes, in case a machine is lost or stolen.
 
4. Keep sensitive data encrypted while it is at rest. or in transit.

5. Keep sensitive data encrypted while it is in transit.
 
6. Control who can decrypt it.
 
7. Decrypt sensitive data only when it is being actively used and at the point of use.
 
8. Keep encryption credentials secure and separate from data.
 
9. Archive encrypted sensitive data in secure software repositories.
(*) Secure GIT repository
(*) Secure Nexus repository
  
10. Archive encryption keys in secure password vaults, separate from the data repositories.

The point of the `santuario-kms` library is to assist with goals 4, 5, 6 and 7 when dealing with XML data. The other goals can be achieved through simple care (goals 1, 2 and 3), straightforward configuration of work environments (goals 2, 3, 8 and 9) and by purchasing an inexpensive, but secure software solutions (goals 9 and 10). The `santuario-kms` by itself is not a magic bullet for data security.

There are industry standards published by the W3 Consortium for encrypting and signing XML data. (See the [References](References).)

* XML Encryption, also known as XML-Enc, is a specification published first as version 1.0 in 2002 and then updated as version 1.1 in 2013.
 
* XML Signature, also called XMLDSig, XML-DSig,  or XML-Sig, is a specification published first in 2002 and then updated in 2008.

By itself, XML Encryption is vulnerable to certain kinds of attack, depending on the encryption algorithm used. The 2013 XML Encryption specification list some general conditions that enable attack against XML encryption:

1. The attacker knows about the format of the cleartext.
2. The attacker is able to submit substantial numbers of ciphertext messages.
3. The attacker is able to send arbitrary ciphertext, based on previous results.
4. The attacker is able to force the server to use the same key (secret key by CBC-based attacks and server's private key by PKCS#1.5 attacks) for processing of the adapted ciphertext.
5. The server attempting to decrypt the ciphertext in some way signals whether the decrypted text is well-formed or not.

A concrete demonstration of an attack on XML Encryption is described by Tibor Jager and Juraj Somorovsky in their article ["How To Break XML Encryption"][8]. Some ideas for defending against the attack are described in an [blog posting by Thomas Roessler][9]. Three recommendations are particularly relevant.

1. Use an an encryption mode for AES that guarantees both confidentiality and integrity; Roessler suggests AES-GCM (Galois/Counter Mode).

2. Use both encryption and signing should be used to secure sensitive data.

3. Reject cipher text that appears modified, if detected by the encryption algorithm (i.e. AES-GCM) or by the signature.

Even with these steps, vulnerabilities can remain with poor enforcement of security policies, or poor implementations. As a result, XML encryption and signing should not be regarded as a panacea. Encrypted and signed data should be kept in secure, access-controlled environments and never released to environments where access is not closely controlled. Encrypted and signed data should be viewed as one layer of security that is part of a multi-tiered security scheme.

[8]: https://www.nds.rub.de/media/nds/veroeffentlichungen/2011/10/22/HowToBreakXMLenc.pdf
[9]: https://www.w3.org/blog/2011/10/some-notes-on-the-recent-xml-e/
