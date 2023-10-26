# Test-AccountLockoutPolicyAdminLockout

## SYNOPSIS

1.2.3 (L1) Ensure 'Allow Administrator account lockout' is set to 'Enabled'

## DESCRIPTION

This policy setting determines whether the built-in Administrator account is subject to the following Account Lockout Policy settings: Account lockout duration, Account lockout threshold, and Reset account lockout counter.

This command will also check any configured Fine Grained Password Policies, to confirm compliance.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-AccountLockoutPolicyAdminLockout
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
1.2.3     (L1) Ensure 'Allow Administrator account lockout' is set to 'Enabled'                               Group Policy Settings     True
```
