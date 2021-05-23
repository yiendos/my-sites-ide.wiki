### Your project path is important

Where you choose to install the `my-sites-ide` is important. Let's say you wanted to host sites(s) at: `~/Sites/new-site`: 

* This would translate to project path of:  
`/Users/somebody/Sites/new-site` 

* With the project name of 
`new-site`

So you would therefore install the `my-site-ide` by issuing the following commands: 

* Create the folder if it doesn't already exist: 
```
mkdir -p ~/Sites/new-site && cd ~/Sites/new-site
```

* Install the IDE 
```
mysites setup
```

* Launch the IDE 
```
new-site spark
```

This can take a while for the first time, we are building apache, nginx, php base images for you. The next time you come to use `mysites setup` for a new project the installation time will be super speedy. 

Then you are able to control the docker instances through commands we've created under the project namespace. So if your project is `new-sites` typing this into the terminal will give you access to these commands. See `Controlling your my-sites-ide` section below.
