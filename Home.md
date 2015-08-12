## What am I doing here? ##

you are here because you love to type couple of instructions on your terminal and see abracadabra magic of Docker technology. you want to be able to deploy your app on any machine anywhere.

## WTF is Docker? ##

According to industry analyst firm 451 Research, "Docker is a tool that can package an application and its dependencies in a virtual container that can run on any Linux server. This helps enable flexibility and portability on where the application can run, whether on premises, public cloud, private cloud, bare metal, etc." (source wikipedia)

## Installation  ##

Make sure first you have installed Docker successfully on your machine!

* install with [boot2Docker](http://boot2docker.io/)(for Mac/Win)

## Post installation ##
After the boot2docker installation is completed, you can check if docker works fine. 

### On Mac ###
* Open terminal
* start boot2docker daemon on your machine by typing in your terminal : `boot2docker up`
* then add following to enable TLS : `$(boot2docker shellinit)` 
* Now try typing `docker ps` and check if you see the list of running containers on your machine.(note: this should be empty at the beginning.)
* Congratulations you can now build images and create container on your machine. 

### On Win  ###
please read the official documentation.


## Idea/Illustration ##



The idea of this illustration is to deploy Docker technology in good use. Here we want to be able to create a so called Dockerfile, push it on the private Bitbucket/Github repository (in this case Dockerize) , hook up Bitbucket with docker registry. and finally build an image by tunneling to a virtual server and expose it to outside world to check out our application. 


# Demo #

 a full stack demo to practice following(you can find the source code on this repository):


* create a simple web application
* create Dockerfile and nginx.conf file for the server
* push it to git repository
* communicate with docker hub
* build a public/private docker image
* pull it from server and create a docker container
* run the container on the server(in this case boot2docker server)
* expose it to the outside world

## I want to try the demo ##
a public dockerimage of this demo has been created for you to test under the name of `solix/dockertest` .

### on your machine ###
1. find out your boot2docker IP in order to use it to expose the demo! type in your terminal `boot2docker ip`
2. pull the demo image : `docker pull solix/dockertest`
3. check if solix/dockertest image is pulled to your machine : `docker images`
4. if image exists you can now create a container and expoe it on port 80 : `docker run -d -p 80:80 solix/dockertest`
5. check if you have created a container successfully : `docker ps`
6. and that's it, open your browser to view the web application type following address: `<your boot2docker ip>/index.html`

### on your own server ###
Coming soon!




## Conclusion ##
following are advantages of using docker technology:
* whenever you push any new commit and make changes to Dockerfile automatically the image gets build in the docker hub.

* You can run parallel containers on servers by running the same images.
* You don't worry about any dependency installation on your machine; that's the beauty of docker technology.
* you can keep your repository private while showing off your project to the world!
* you don't need to document the dependency configuration over and over and explain it to your fellow developer mate in the team.




