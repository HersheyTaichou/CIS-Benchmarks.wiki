# Test-PasswordPolicyRelaxMinimumPasswordLengthLimits

## SYNOPSIS

1.1.6 (L1) Ensure 'Relax minimum password length limits' is set to 'Enabled'

## DESCRIPTION

This policy setting determines whether the minimum password length setting can be increased beyond the legacy limit of 14 characters.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-PasswordPolicyRelaxMinimumPasswordLengthLimits
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
1.1.6     (L1) Ensure 'Relax minimum password length limits' is set to 'Enabled'                              Group Policy Settings     True
```
