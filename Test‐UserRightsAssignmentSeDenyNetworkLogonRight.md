# Test-UserRightsAssignmentSeDenyNetworkLogonRight

## SYNOPSIS

2.2.20 Ensure 'Deny access to this computer from the network' to include 'Guests' (DC only)
2.2.21 Ensure 'Deny access to this computer from the network' to include 'Guests, Local account and member of Administrators group' (MS only)

## DESCRIPTION

This policy setting prohibits users from connecting to a computer from across the network, which would allow users to access and potentially modify data remotely. In high security environments, there should be no need for remote users to access data on a computer. Instead, file sharing should be accomplished through the use of network servers. This user right supersedes the "Access this computer from the network" user right if an account is subject to both policies.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeDenyNetworkLogonRight
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.20    (L1) Ensure 'Deny access to this computer from the network' to include 'Guests' (DC only)           Group Policy Settings     True
```
