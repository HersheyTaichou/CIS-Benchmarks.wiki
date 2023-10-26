# Test-SystemObjectsProtectionMode

## SYNOPSIS

2.3.15.2 (L1) Ensure 'System objects: Strengthen default permissions of internal system objects (e.g. Symbolic Links)' is set to 'Enabled'

## DESCRIPTION

This policy setting determines the strength of the default discretionary access control list (DACL) for objects.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-SystemObjectsProtectionMode
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.15.2  (L1) Ensure 'System objects: Strengthen default permissions of internal system objects (e.g. Sym... Group Policy Settings     True
```
