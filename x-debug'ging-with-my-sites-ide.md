### Debugging your project with xdebug 

xdebug is an essential tool for really getting to heart of your web applications. Performance does take a hit though, when xdebug is enabled. It is for this reason, that xdebug is not installed into the php image as standard. However, hot switching between images is a snap with `new-site xdebug:status`

`new-site xdebug:status enable` to tear down your existing containers (safely with a db export) and rebuild the php-fpm image with xdebug support. 

`new-site xdebug:status disable` to tear down your existing containers (safely with a db export) and rebuild the php-fpm image with xdebug enabled


### Triggers 

Even with xdebug enabled, there are times you want to inspect your code, and others when you just need the code to execute normally. Therefore to give this extra layer of control, my-sites-ide is configured to accept a trigger: 

Used in conjunction with:
https://chrome.google.com/webstore/detail/xdebug-helper/eadndfjplgieldjbigjakmdgkmoaaaoc?hl=en

Providing the correct request details is a snap: 
![chrome-xdebug-extension-configuration](https://user-images.githubusercontent.com/3769817/119254801-5c2ca500-bbb0-11eb-8d53-78a0e0d6b2d5.png)

Now when you set the Chrome xdebug extension to `debug` additional request parameters will be injected into the headers of the request, that enable phpstorm to `listen` and intercept.
