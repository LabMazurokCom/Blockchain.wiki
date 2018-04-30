Download [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli#download-and-install) and log in to Heroku with the command

```
heroku login
```

You'll be asked to enter your email and password.

***

If you deploy a new app then create it with Heroku CLI:

```
heroku create your_app_name
```

If you run

```
heroku create
```

then Heroku will generate name automatically. It will be something like mystic-wind-83 or thawing-inlet-61413.

Anyway you can later rename your app:

https://devcenter.heroku.com/articles/renaming-apps


***
Install git following these instructions:

https://git-scm.com/book/en/v2/Getting-Started-Installing-Git.

***

If the app is already deployed to Heroku you can get its current code with the following command in Heroku CLI:

```
heroku git:clone -a application_name
```

It will clone the app folder to your current working directory. Of course you have to log in to Heroku before using this.

***

Python application needs a couple of files which specify its dependencies and the way Heroku must run it.

List all the necessary Python modules in requirements.txt file. You can optionally specify the exact or minimal module version. Here's an example:
```
aiohttp==3.1.3
async-timeout>=2.0
pyrebase
```

One way to automate the creation of this file is to run

```
pip freeze > requirements.txt
```

from command line. But it's definitely not the best option since it will mention ALL the modules installed. 

***

You will also need to a special file called Procfile. Here's the description from [Heroku docs](https://devcenter.heroku.com/articles/procfile):

> It should be named Procfile exactly, and not anything else. For example, Procfile.txt is not valid. The file should be a simple text file.
> The file must be placed in the root directory of your application. It will not function if placed in a subdirectory.