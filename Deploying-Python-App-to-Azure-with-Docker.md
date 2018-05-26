1) You are supposed to have Docker installed on your machine.

Read about technical requirements and installation steps here:

https://docs.docker.com/docker-for-mac/install/#install-and-run-docker-for-mac

Download the latest Docker version from here (you'll need to register or log in to download):

https://store.docker.com/editions/community/docker-ce-desktop-mac

2) Your app must have requirements.txt file with full list of packages required to run your app. You can specify minimum or exact version of a package if you need. Here's an example of how this file might look like:

```
aiohttp==3.1.3
async-timeout>=2.0
pyrebase
```