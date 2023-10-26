# Test-NetworkSecuritySupportedEncryptionTypes

## SYNOPSIS

2.3.11.4 (L1) Ensure 'Network security: Configure encryption types allowed for Kerberos' is set to 'AES128_HMAC_SHA1, AES256_HMAC_SHA1, Future encryption types'

## DESCRIPTION

This policy setting allows you to set the encryption types that Kerberos is allowed to use.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-NetworkSecuritySupportedEncryptionTypes
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.11.4  (L1) Ensure 'Network security: Configure encryption types allowed for Kerberos' is set to 'AES12... Group Policy Settings     True
```
