# Lab 01: Password Security

## Goal
Understand what makes a password strong or weak, and how to protect accounts in daily IT support work.

## Why It Matters
Weak and reused passwords are one of the most common ways accounts get hacked. Most attacks do not need advanced skills. Attackers simply try common passwords or passwords leaked from other websites.

## Common Password Attacks
| Attack | How it works |
|---|---|
| Brute force | The attacker tries every possible combination. |
| Dictionary attack | The attacker tries common words and known passwords (for example `password123`). |
| Credential stuffing | The attacker uses leaked email and password pairs on other websites. |
| Phishing | The user is tricked into typing the password on a fake page. |

## What Makes a Strong Password
- At least 12 characters (longer is better)
- A mix of upper case, lower case, numbers and symbols
- Not a name, birth date, phone number or common word
- A different password for every account
- Better still: a passphrase of 4 or more random words, for example `blue-river-lamp-seven`

## Practical Protection Checklist
1. Use a password manager to create and store unique passwords.
2. Turn on multi-factor authentication (MFA) on email, banking and work accounts.
3. Never share passwords by chat, email or phone.
4. Change a password at once if a website reports a data breach.
5. Check if an email address appeared in a breach at haveibeenpwned.com.
6. For IT admins: lock accounts after repeated failed logins and log the attempts.

## Related Project
A small Python tool that checks password strength: [password_strength_checker.py](https://github.com/Lateef-Salaudeen/Python-Projects/blob/main/password_strength_checker.py)

## Key Lessons
- Length matters more than complexity tricks.
- Reusing passwords is dangerous, even if each one is strong.
- MFA protects the account even when the password is stolen.
