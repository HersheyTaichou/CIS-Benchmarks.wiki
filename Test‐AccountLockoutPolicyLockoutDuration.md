# Test-AccountLockoutPolicyLockoutDuration

## SYNOPSIS

1.2.1 (L1) Ensure 'Account lockout duration' is set to '15 or more minute(s)'

## DESCRIPTION

This policy setting determines the length of time that must pass before a locked account is unlocked and a user can try to log on again.

This command will also check any configured Fine Grained Password Policies, to confirm compliance.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-AccountLockoutPolicyLockoutDuration
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
1.2.1     (L1) Ensure 'Account lockout duration' is set to '15 or more minute(s)'                             Group Policy Settings     True
```
