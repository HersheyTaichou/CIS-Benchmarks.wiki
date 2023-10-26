# Test-UserRightsAssignmentSeBatchLogonRight

## SYNOPSIS

2.2.36 Ensure 'Log on as a batch job' is set to 'Administrators' (DC Only)

## DESCRIPTION

This policy setting allows accounts to log on using the task scheduler service. Because the task scheduler is often used for administrative purposes, it may be needed in enterprise environments. However, its use should be restricted in high security environments to prevent misuse of system resources or to prevent attackers from using the right to launch malicious code after gaining user level access to a computer.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeBatchLogonRight
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.36    (L2) Ensure 'Log on as a batch job' is set to 'Administrators' (DC Only)                            Group Policy Settings     True
```
