* New behavior in git 2.0 makes it more reliable to use `git commit -a -m "*"` than `git commit -a`
* If you are a mac user, git will ask for access to your keychain when performing pushes.  Don't allow access, as it will lock you into a single username/credential space and it will override your git config.
* Apparently there is no git update
* If I get a certificate error on a windows machine with a user profile install, to resolve, I can do: `git config --system http.sslcainfo "C:\Users\nbade\AppData\Local\Programs\Git\mingw64\ssl\certs\ca-bundle.crt`

But if I wanted to make it a separate line with its own formatting:

```
git config --system http.sslcainfo "C:\Users\nbade\AppData\Local\Programs\Git\mingw64\ssl\certs\ca-bundle.crt
```


## windows
Delete working copy: `rmdir /s /q itc-134`
