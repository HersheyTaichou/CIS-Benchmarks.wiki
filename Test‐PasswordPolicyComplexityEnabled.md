# Test-PasswordPolicyComplexityEnabled

## SYNOPSIS

1.1.5 (L1) Ensure 'Password must meet complexity requirements' is set to 'Enabled'

## DESCRIPTION

This policy setting checks all new passwords to ensure that they meet basic requirements for strong passwords.

When this policy is enabled, passwords must meet the following minimum requirements:
• Not contain the user's account name or parts of the user's full name that exceed two consecutive characters
• Be at least six characters in length
• Contain characters from three of the following categories:
    o English uppercase characters (A through Z)
    o English lowercase characters (a through z)
    o Base 10 digits (0 through 9)
    o Non-alphabetic characters (for example, !, $, #, %)
    o A catch-all category of any Unicode character that does not fall under the previous four categories. This fifth category can be regionally specific.

This command will also check any configured Fine Grained Password Policies, to confirm compliance.

## EXAMPLE

-------------------------- EXAMPLE 1 --------------------------

```PowerShell
Test-PasswordPolicyComplexityEnabled
```

```text
Number    Name                                                                                                Source                    Pass    
--------- ------------------                                                                                  ------                    ----    
1.1.5     (L1) Ensure 'Password must meet complexity requirements' is set to 'Enabled'                        Group Policy Settings     True
```
