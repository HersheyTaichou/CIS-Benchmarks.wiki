# Test-UserRightsAssignmentSeIncreaseBasePriorityPrivilege

## SYNOPSIS

2.2.33 Ensure 'Increase scheduling priority' is set to 'Administrators, Window Manager\Window Manager Group'

## DESCRIPTION

This policy setting determines whether users can increase the base priority class of a process. (It is not a privileged operation to increase relative priority within a priority class.) This user right is not required by administrative tools that are supplied with the operating system but might be required by software development tools.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-UserRightsAssignmentSeIncreaseBasePriorityPrivilege
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
2.2.33    (L1) Ensure 'Increase scheduling priority' is set to 'Administrators, Window Manager\Window Mana... Group Policy Settings     True
```
