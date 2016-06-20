Cross compiling to bin folder

$ env GOOS=windows go build -o bin/fileupload-win32 # windows
$ env GOOS=darwin go build -o bin/fileupload-darwin # darwin / Mac
$ env GOOS=linux go build -o bin/fileupload-linux # linux