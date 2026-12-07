# Login investigation

## Password-box attack

Write after each label. For "Input tested," copy exactly what you typed in the password box. For "First flag," copy the whole `CTF{...}` message, including the braces.

Input tested: ' OR '1'='1

Why it worked: Single quotes work as a skeleton key and can bypass security.

First flag: CTF{single_quotes_are_a_skeleton_key}

## Admin attack

Paste just the username on the empty line between the triple backticks.

```text
admin'--
```

Why it worked: Same logic as the earlier single quotes, but this time it comments out the rest of the line to bypass security.

Admin flag: CTF{a_dash_dash_walked_past_the_password}

## Repair

What changed in ctf_target.py, and why does it stop both attacks? 
The main change is that by using question marks, the system is now asking for usernames and passwords that are actual data points or pieces of text rather than a part of the sql. An attempt to bypass will not be accepted because their strings are not even being sought out anymore.
