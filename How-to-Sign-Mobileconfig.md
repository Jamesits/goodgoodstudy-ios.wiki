```shell
openssl smime \
-sign \
-signer your-cert.pem \
-inkey your-priv-key.pem \
-certfile intermediate.crt \
-nodetach \
-outform der \
-in ConfigProfile.mobileconfig \
-out ConfigProfile_signed.mobileconfig
```

From: https://www.steveneppler.com/blog/2011/02/09/signing-ios-mobileconfig-files-with-your-certificate