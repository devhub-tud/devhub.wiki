Devhub uses SMTP to notify users about failing commits. The SMTP properties are stored in the `config.properties` file in the resources folder. The following properties should be set:

* SMTP hostname
* SMTP sender address
* Optional username and password

Here at the TU delft we use these settings:
```properties
# The hostname of the SMTP server.
smtp-server.host = smtp.tudelft.nl

# The no-reply address to use when sending e-mails.
smtp-server.origin = no-reply@devhub.ewi.tudelft.nl

# The username and password to use when authenticating with the SMTP server. 
# Leave blank if you wish to use anonymous access.
# smtp-server.user = <username> 
# smtp-server.pass = <password>
```

These properties are equivalent to the [javax.mail](https://javamail.java.net/nonav/docs/api/com/sun/mail/smtp/package-summary.html) properties.