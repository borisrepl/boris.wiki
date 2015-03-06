### 1. As a pre-built phar file

Boris is available for download as a Phar archive:

  - https://github.com/borisrepl/boris/releases/download/v1.0.8/boris.phar

Simply download it and run it.

    curl -L -O https://github.com/borisrepl/boris/releases/download/v1.0.8/boris.phar
    chmod +x boris.phar
    sudo mv boris.phar /usr/local/bin/boris

### 2. Via packagist

For use with composer.

  - https://packagist.org/packages/borisrepl/boris
  
Can be installed globally via:
  
    composer global require 'borisrepl/boris=1.0.*'
    ~/.composer/vendor/bin/boris

### 3. Directly from this repo

This is great if you want to stay really up-to-date. I don't commit unstable
code to master, ever.

    git clone git://github.com/borisrepl/boris.git
    cd boris
    ./bin/boris

### 4. Build your own phar

You can also build a PHAR file using [Box](http://box-project.org/):

    box build

This will create a `boris.phar` file. Feel free to move it into your bin
directory:

    chmod +x boris.phar
    mv boris.phar /usr/local/bin/boris

### Pro Tip

Add boris to your $PATH for easy access.
