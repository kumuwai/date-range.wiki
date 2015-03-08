Installation
------------
Install the package via Composer. Edit your composer.json file to require kumuwai/date-range.

    "require": {
        "kumuwai/date-range": "dev-master"
    }

I have not put this on packagist, yet, so you'll also need to define where to get it:

    "repositories": [
        {
            "type": "vcs",
            "url":  "https://github.com/kumuwai/date-range"
        },

Next, update Composer from the terminal:

    composer update

