```bash
function viewDir()
{
  local path=$1
  local prefix="$2"
  local name=""
  for file in "$path"/*
  do 
    name=${file##*/}
    name=${name%.*}
    if [ -f "$file" ]
    then
      echo "$prefix* [$name]($name)"
    fi
    if [ -d "$file" ]
    then
      echo "$prefix* [**$name**]($name-home)"
      viewDir "$file" "  $prefix" | sed '/[hH]ome)/d' | sed 's@^  @@' | grep -v ".pri" | tee "$file/$name-home.md" | sed 's@^@  @'
    fi
  done
}
viewDir . > Home.md
```

