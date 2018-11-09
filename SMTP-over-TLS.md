To improve security, you can enable and configure `TLS` support in postfix

Edit `/etc/postfix/main.cf` and add this:

```
smtpd_tls_security_level = may
smtp_tls_security_level = may
smtpd_tls_mandatory_protocols = TLSv1.2 TLSv1.3
smtp_tls_mandatory_protocols  = TLSv1.2 TLSv1.3
smtpd_tls_protocols           = TLSv1.2 TLSv1.3
smtp_tls_protocols            = TLSv1.2 TLSv1.3
smtpd_tls_exclude_ciphers     = aNULL, LOW, EXP, MEDIUM, ADH, AECDH, MD5, DSS, ECDSA, CAMELLIA128, 3DES, CAMELLIA256, RSA+AES, eNULL
```

Then restart `postfix` with `systemctl restart postfix`