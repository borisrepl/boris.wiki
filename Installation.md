### 1. As a pre-built phar file

Boris is available for download as a Phar archive:

  - https://github.com/d11wtq/boris/releases/download/v1.0.8/boris.phar

Simply download it and run it.

    curl -L -O https://github.com/d11wtq/boris/releases/download/v1.0.8/boris.phar
    chmod +x boris.phar
    sudo mv boris.phar /usr/local/bin/boris

### 2. Via packagist

For use with composer.

  - https://packagist.org/packages/d11wtq/boris
  
Can be installed globally via:
  
    composer global require 'd11wtq/boris=1.0.*'
    ~/.composer/vendor/bin/boris

### 3. Directly from this repo

This is great if you want to stay really up-to-date. I don't commit unstable
code to master, ever.

    git clone git://github.com/d11wtq/boris.git
    cd boris
    ./bin/boris
