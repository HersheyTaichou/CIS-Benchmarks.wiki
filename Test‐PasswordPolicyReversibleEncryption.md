# Test-PasswordPolicyReversibleEncryption

## SYNOPSIS

1.1.7 (L1) Ensure 'Store passwords using reversible encryption' is set to 'Disabled'

## DESCRIPTION

This policy setting determines whether the operating system stores passwords in a way that uses reversible encryption, which provides support for application protocols that require knowledge of the user's password for authentication purposes. Passwords that are stored with reversible encryption are essentially the same as plaintext versions of the passwords.

This command will also check any configured Fine Grained Password Policies, to confirm compliance.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-PasswordPolicyReversibleEncryption
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
1.1.7     (L1) Ensure 'Store passwords using reversible encryption' is set to 'Disabled'                      Group Policy Settings     True
```
