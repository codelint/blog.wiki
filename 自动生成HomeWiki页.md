```bash


 \
| sed '/^\[Home\]/d;/^\[_.*/d' \
| sed 's@^@* @' > Home.md
```

