## Cross compiling to bin folder

### script:
```bash
$ env GOOS=windows go build -o bin/fileupload-win32 # windows
$ env GOOS=darwin go build -o bin/fileupload-darwin # darwin / Mac
$ env GOOS=linux go build -o bin/fileupload-linux # linux
```
## output

```bash
Cross compiling for windows, mac, linux\n
-----------------------------------------
[BEGIN] Compiling for windows to bin/fileupload-win32\n
[DONE] Compiling for windows to bin/fileupload-win32\n
-----------------------------------------
[BEGIN] Compiling for mac to bin/fileupload-darwin\n
[DONE] Compiling for mac to bin/fileupload-darwin\n
-----------------------------------------
[BEGIN] Compiling for linux to bin/fileupload-linux\n
[DONE] Compiling for linux to bin/fileupload-linux\n

real	0m20.808s
user	0m43.454s
sys	0m5.833s
```