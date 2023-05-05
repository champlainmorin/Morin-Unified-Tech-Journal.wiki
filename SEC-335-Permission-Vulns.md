# Permission Vulnerabilities

The two commands I used:

```bash
For SUID files:
find / -perm -4000 -print 2>/dev/null
```

```bash
For world writable files:
find / -type f -perm /o=w -maxdepth 10 2>/dev/null
```