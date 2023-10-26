# Test-ShutdownShutdownWithoutLogon

## SYNOPSIS

2.3.13.1 (L1) Ensure 'Shutdown: Allow system to be shut down without having to log on' is set to 'Disabled'

## DESCRIPTION

This policy setting determines whether a computer can be shut down when a user is not logged on.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-ShutdownShutdownWithoutLogon
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.13.1  (L1) Ensure 'Shutdown: Allow system to be shut down without having to log on' is set to 'Disabled'  Group Policy Settings     True
```
