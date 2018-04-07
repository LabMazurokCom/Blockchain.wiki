1) Install PHP: [https://php-osx.liip.ch/](https://php-osx.liip.ch/)
2) Download composer: [https://getcomposer.org/download/](https://getcomposer.org/download/)
3) Install Composer: https://getcomposer.org/doc/00-intro.md#locally
4) Make Composer accessible from terminal: https://getcomposer.org/doc/00-intro.md#globally
5) Install Heroku console and check all the requirements: https://devcenter.heroku.com/articles/getting-started-with-php#set-up
6) Clone the repository and add composer.json:
    git clone https://github.com/path_to_repository
    cd repository_name
    composer install
    (follow the instructions of Composer)
7) Preparing git:
    git init
    heroku git:remote -a application_name
8) Deploy app to Heroku:
    git add .
    git commit -m "commit_commentary"
    git push heroku master
9) Open app in web-browser:
    heroku open

