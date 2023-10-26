# Test-InteractiveLogonScRemoveOption

## SYNOPSIS

2.3.7.9 (L1) Ensure 'Interactive logon: Smart card removal behavior' is set to 'Lock Workstation' or higher

## DESCRIPTION

This policy setting determines what happens when the smart card for a logged-on user is removed from the smart card reader.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-InteractiveLogonScRemoveOption
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.7.9   (L1) Ensure 'Interactive logon: Smart card removal behavior' is set to 'Lock Workstation' or higher Group Policy Settings     True
```
