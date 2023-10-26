# Test-InteractiveLogonInactivityTimeoutSecs

## SYNOPSIS

2.3.7.3 (L1) Ensure 'Interactive logon: Machine inactivity limit' is set to '900 or fewer second(s), but not 0'

## DESCRIPTION

Windows notices inactivity of a logon session, and if the amount of inactive time exceeds the inactivity limit, then the screen saver will run, locking the session.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-InteractiveLogonInactivityTimeoutSecs
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.3.7.3   (L1) Ensure 'Interactive logon: Machine inactivity limit' is set to '900 or fewer second(s), but... Group Policy Settings     True
```
