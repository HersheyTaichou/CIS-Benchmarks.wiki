# Test-InteractiveLogonDontDisplayLastUserName

## SYNOPSIS

2.3.7.2 (L1) Ensure 'Interactive logon: Don't display last signed-in' is set to 'Enabled'

## DESCRIPTION

This policy setting determines whether the account name of the last user to log on to the client computers in your organization will be displayed in each computer's respective Windows logon screen.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-InteractiveLogonDontDisplayLastUserName
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.7.2   (L1) Ensure 'Interactive logon: Don't display last signed-in' is set to 'Enabled'                   Group Policy Settings     True
```
