```bash
function viewDir()
{
  local path=$1
  local prefix="$2"
  local name=""
  for file in "$path"/*
  do 
    name=${file##*/}
    name=${name%%.*}
    if [ -f "$file" ]
    then
      echo "$prefix* [$name]($name)"
    fi
    if [ -d "$file" ]
    then
      echo "$prefix* [$name]($name-home)"
      viewDir "$file" "  $prefix" | sed 's@^  @@' | tee "$file/$name-home.wiki" | sed 's@^@  @'
    fi
  done
}
viewDir . > Home.md
```

