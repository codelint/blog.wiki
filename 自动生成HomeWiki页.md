```bash
for file in *
do 
  echo "[${file%%.*}](${file%%.*})"
done \
| sed '/^\[Home\]/d;/^\[_.*/d' \
| sed 's@^@* @' > Home.md
```

