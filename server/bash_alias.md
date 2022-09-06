```bash
function convert.mp3(){
    local fn name ext
    type ffmpeg >/dev/null
    if [ $? -gt 0 ]
    then 
        echo "[ERROR] do not supported for convert without command[ffmpeg]"
        return 0
    fi
    while [[ $# -gt 0 ]]
    do
        fn="$1"
        shift
        name="${fn%.*}"
        ext="${fn##*.}"
        echo "convert file[$fn] to [$name.mp3]"
        case $ext in 
            m4a)
            ffmpeg -i "$fn" -acodec libmp3lame -ab 128k "$name.mp3"
            ;;
            *)
            echo "[ERROR] do not supported for convert [$ext] to [mp3]"
            ;;
        esac
    done
}
```

