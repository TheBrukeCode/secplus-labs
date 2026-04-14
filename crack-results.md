# Hash Cracking Lab Results

| Algorithm | Speed         | Time to Crack | Status  |
|-----------|---------------|---------------|---------|
| MD5       | 68,369 H/s    | 0 seconds     | Cracked |
| SHA1      | 1,358,400 H/s | 0 seconds     | Cracked |
| bcrypt    | 31 H/s        | 5+ days       | Running |

## Key Takeaway
MD5 and SHA1 are unsuitable for password storage.
bcrypt with cost factor 12 is exponentially harder to crack
due to intentional computational expense (4,096 iterations).
