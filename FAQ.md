## Testing
### When I try to start Karma, it fails to launch PhantomJS. What should I do?
PhantomJS has a runtime dependency on a library that often is not installed. To fix this on Ubuntu, run the following:

    sudo apt-get install libfontconfig1