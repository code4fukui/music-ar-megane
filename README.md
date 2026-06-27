# music-ar-megane

## how to make

download from the SUNO's playlist URL
```sh
deno -A https://code4fukui.github.io/music-opendata-fukui/download.js https://suno.com/playlist/96def62e-5beb-4a56-b269-01e5c22538fc
```

download the music player app
```sh
wget https://code4fukui.github.io/music-ar-megane/index.html
```

test on local
```sh
deno run -RN jsr:@std/http/file-server
```
open http://localhost:8000/ on your browser

