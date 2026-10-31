# Data Protection key

The API encrypts some stored values. The keys for this are in the database, in the Data Protection keyring. A certificate that you provide encrypts the keyring. The key to the keyring is therefore not in the database.

## Warning

If you lose the certificate, every protected value becomes unrecoverable. A database backup does not include the certificate. Keep a copy of the PFX file and its password outside the host, for example in a password manager.

## Create the certificate

You need OpenSSL.

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 3650 \
  -keyout key.pem -out cert.pem -subj "/CN=panorama-music"

openssl pkcs12 -export -inkey key.pem -in cert.pem \
  -out keyring.pfx -passout pass:CHOOSE_A_STRONG_PASSWORD

base64 -w0 keyring.pfx
```

Put the output of the last command in `DataProtection__CertificateBase64`. Put the password in `DataProtection__CertificatePassword`.

Then keep `keyring.pfx` and the password in a safe place, and delete `key.pem` and `cert.pem` from the host.

## Behaviour at startup

If the certificate or the password is missing, the API stops at startup with a clear error. It never falls back to an unencrypted keyring.

## Rules

- Do not change `DataProtection__ApplicationName` after the first start.
- To replace the certificate, keep the old one until you have read the ASP.NET Core documentation on key rings. A wrong replacement can make stored values unreadable.
