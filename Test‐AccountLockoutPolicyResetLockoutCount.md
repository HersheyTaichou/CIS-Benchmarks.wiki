# Test-AccountLockoutPolicyResetLockoutCount

## SYNOPSIS

1.2.4 (L1) Ensure 'Reset account lockout counter after' is set to '15 or more minute(s)'

## DESCRIPTION

This policy setting determines the length of time before the Account lockout threshold resets to zero.

This command will also check any configured Fine Grained Password Policies, to confirm compliance.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-AccountLockoutPolicyResetLockoutCount
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
1.2.4     (L1) Ensure 'Reset account lockout counter after' is set to '15 or more minute(s)'                  Group Policy Settings     True
```
