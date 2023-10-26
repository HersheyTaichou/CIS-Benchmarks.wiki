# Test-UserRightsAssignmentSeRemoteShutdownPrivilege

## SYNOPSIS

2.2.29 Ensure 'Force shutdown from a remote system' is set to 'Administrators'

## DESCRIPTION

This policy setting allows users to shut down Windows Vista-based or newer computers from remote locations on the network. Anyone who has been assigned this user right can cause a denial of service (DoS) condition, which would make the computer unavailable to service user requests. Therefore, it is recommended that only highly trusted administrators be assigned this user right.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeRemoteShutdownPrivilege
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.29    (L1) Ensure 'Force shutdown from a remote system' is set to 'Administrators'                        Group Policy Settings     True
```
