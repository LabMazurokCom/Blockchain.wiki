1) Install PHP: [https://php-osx.liip.ch/](https://php-osx.liip.ch/)
2) Download composer: [https://getcomposer.org/download/](https://getcomposer.org/download/)
3) Make Composer accessible from terminal: https://getcomposer.org/doc/00-intro.md#globally
4) Install Heroku console and check all the requirements: https://devcenter.heroku.com/articles/getting-started-with-php#set-up
5) Clone the repository and add composer.json: <br/>
    git clone https://github.com/path_to_repository <br/>
    cd project_folder <br/>
    composer init <br/>
    (follow the instructions of Composer)
6) Login to Heroku:<br/>
    heroku login<br/>
    e-mail:<br/>
    password:<br/>
7) Preparing git:<br/>
    git init<br/>
    (if new applications is created) heroku create application_name<br/>
    heroku git:remote -a application_name<br/>
8) Deploy app to Heroku:<br/>
    git add .<br/>
    git commit -m "commit_commentary"<br/>
    git push heroku master<br/>
9) Open app in web-browser:<br/>
    heroku open<br/>

