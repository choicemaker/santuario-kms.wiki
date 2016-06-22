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

The point of the `santuario-kms` library is to assist with goals 4, 5, 6 and 7 when dealing with XML data. The other goals can be achieved through simple care (goals 1, 2 and 3), straightforward configuration of work environments (goals 2, 3, 8 and 9) and by purchasing an inexpensive, but secure software solutions (goals 9 and 10).


***

[HOME](Home)
