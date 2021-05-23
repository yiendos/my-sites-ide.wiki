Now you are going to need to add the global `~./composer/vendor/bin` to your path if you haven't already done this. 

To do this temporarily for the session of your terminal screen: 

```
export PATH=$PATH:~/.composer/vendor/bin
````

Or a more permanent solution: 

```
echo 'export PATH="$PATH:$HOME/.composer/vendor/bin"' >> ~/.bashrc

source ~/.bashrc
```

Or if you use zshrc: 

```
echo 'export PATH="$PATH:$HOME/.composer/vendor/bin"' >> ~/.zshrc

source ~/.zshrc && 
```