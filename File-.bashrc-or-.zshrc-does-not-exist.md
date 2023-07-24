# Command

Well, in order to solve this... try typing this command:
```
echo $SHELL
```
Now it may show something like this:
`/data/data/com.termux/files/usr/bin/zsh`

or

`/data/data/com.termux/files/usr/bin/bash`

# Solving

If it shows `/data/data/com.termux/files/usr/bin/zsh`
Then do:
```
cd ; touch .zshrc
```
Or if it shows `/data/data/com.termux/files/usr/bin/bash`
Then do this command:
```
cd ; touch .bashrc
```

Now try running the script again.