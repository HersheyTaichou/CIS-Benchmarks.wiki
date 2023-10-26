# Test-PasswordPolicyMaxPasswordAge

## SYNOPSIS

1.1.2 (L1) Ensure 'Maximum password age' is set to '365 or fewer days, but not 0'

## DESCRIPTION

This policy setting defines how long a user can use their password before it expires.

This command will also check any configured Fine Grained Password Policies, to confirm compliance.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-PasswordPolicyMaxPasswordAge
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
1.1.2     (L1) Ensure 'Maximum password age' is set to '365 or fewer days, but not 0'                         Group Policy Settings     True
```
