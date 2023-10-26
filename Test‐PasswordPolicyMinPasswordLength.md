# Test-PasswordPolicyMinPasswordLength

## SYNOPSIS

1.1.4 (L1) Ensure 'Minimum password length' is set to '14 or more character(s)'

## DESCRIPTION

This policy setting determines the least number of characters that make up a password for a user account. In enterprise environments, the ideal value for the Minimum password length setting is 14 characters, however you should adjust this value to meet your organization's business requirements.

This command will also check any configured Fine Grained Password Policies, to confirm compliance.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-PasswordPolicyMinPasswordLength
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
1.1.4     (L1) Ensure 'Minimum password length' is set to '14 or more character(s)'                           Group Policy Settings     True
```
