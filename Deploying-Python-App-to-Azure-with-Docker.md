1) You are supposed to have Docker installed on your machine.

Read about technical requirements and installation steps here:

https://docs.docker.com/docker-for-mac/install/#install-and-run-docker-for-mac

Download the latest Docker version from here (you'll need to register or log in to download):

https://store.docker.com/editions/community/docker-ce-desktop-mac

2) There must be requirements.txt file in the root directory of your app. This file should contain full list of non-stdlib packages required to run your app. You can specify minimum or exact version of any package if you need. Here's an example:

```
aiohttp==3.1.3
async-timeout>=2.0
pyrebase
```

And one more example:

```
aiohttp
async-timeout
Flask
pymongo
```

***

The following steps are mainly taken from here: https://www.jamessturtevant.com/posts/Deploying-Python-Website-To-Azure-Web-with-Docker/#create-and-configure-your-azure-web-app

***

3) Create Dockerfile

In the root directory of your Python App create a file called Dockerfile (without any file extensions).

```
touch Dockerfile
```

Open this file and add the following:

```
FROM python:3.6

RUN mkdir /code
WORKDIR /code
ADD . /code/
RUN pip install -r requirements.txt

EXPOSE 5000
CMD ["python", "/code/app.py"]
```

This Dockerfile uses the official Python Base image. The Dockerfile then creates a folder **_code_** and copies all the files from the current directory into the docker image. Next, it runs **_pip_** which installs all the library dependencies from the requirements.txt file. It opens the port 5000 and finally runs the command that launches the app. This example supposes that one needs to run **_app.py_** file to start your app and that app requires port 5000 to be opened (for example this port is required to run Flask).

4) Build Docker image

o get your app ready for Deployment on Azure you need to build your docker image from your dockerfile. Run the following from your command prompt in the folder where you created your Dockerfile:

```
docker build -f Dockerfile -t myappname:latest .
```

