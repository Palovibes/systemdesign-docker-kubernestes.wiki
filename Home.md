Docker is a program that allows you to containerize your application in the form of reusable images. Docker enables us to create an image of our application with all the required dependencies prepackaged into images that can be instantly deployed in any environment. Kubernetes powers deployment and management  of these docker images across large clusters by providing self healing and auto scaling features. 


## In an interview given to Jetstack, Alex Drahon, an EMEA Cloud Architect, RedHat, talks about how there were no containers to package your app before Docker. He further mentions that before Docker, "there was Open Shift, it is a platform as a service solution designed for enterprises that wanted to deploy or build a pass in their internal infrastructure similar to Roku. Past projects have been designed around the developer experience with the idea that you choose components most of the time is going to be languages, framework, back-end databases sometimes messaging frameworks these were the requirements for the app. Then you bring your code and your data and you run that on a slice of a server that's the general idea." (Meetupvideo, 2015)

You don't need to worry about managing that stuff you take your slice, and you check your requirement to push your code and that's it.

this is the slice of the system for open shift or other platforms as a service projects was a container, kind of a container, at the time they build it there was not anything like docker. Even alexa was ready for that. They implemented it based on several tech that were available in the Linux world. it was a unique order of people that work with that. Is not really one piece of tech is several things. first is the 

### containment for a resource point of view 

you give a slice, you want different users different projects to have only part of this environment and not everything so you contain a project or an application to an amount of memory an amount of CPU time this was achieved with C GROUPS, which what an everybody uses in the Linux world for that. Then you need a level of separation of resources because you are in the same environment so things like networking the application wants to have possibly an IP address give the illusion to the application that it is running on the server this was achieved with name spaces,

what is name space?
If in my container if I'm route does not mean I'm route in other container in the host. Is just about hiding global resources 

security aspect of it:
you don't want the container to be able to take over the host and get privileges in other containers and so on.

these were the 3 things that made openshift a container based solution.
1 using c groups for resources 
2 using namespace for resource id and aliasing 
3 using Linux for security and containment 

The idea was that openshift was evolving maturing waiting for alexi to be the future standard container solution for linux that they could drop that they were building themselves and just use Alexi. 

But down the road alexi faced docker as an open source tech. The interest and adoption was very rapid. the linux and rail teams and the open shift team were interested in containers. even customers were interested. the curiosity and adoption testing it looking at it was very fast and it really took off. where people started contributing and so on , 


from an open shift pov which was the project mostly interested in container and redi it did cover some similar to docker but with a different 
one fo the things as the layered image format. When it appeared it was a brilliant idea, the containers were based on something you can move around. Containers were some kind of run time thing, where you run your stuff, but with layer image format you have something which is the object you're going to run with the kind of package of everything but also docker has the idea of workflow which is you have these images you can build on top of them same abstraction in open shift where you are saying oh this is cartridge porstgres SQL PHP cartridge or compnen t or whatever but with a kira implementation in the sense that all this in docker is an image you can build and change the totality is.

in that sense the workflow was a strong opinion not just saying oh these are container good runtime thing to slice a server into multiple environments and also good for resources management and give a small part of environment to developers and they are going to use libraries. You are going to have these images and you can take and build on top off and redistribute potentially this is the workflow very opininated. It gave you an id of how you would do stuff. Odl school linux developers said this is not new but this the point it does not always have to be new. the openshift team switched to docker for their next gen. 


their own format for doing stuff like components if I want to deploy python framework in my app I get it as a requirement this is something that was packaged in a way specific to openshift but with docker you take an IMAGE you can have images from vendors, dynamic a defacto standard. The comes K8s, it was like player 3 has entered the game. Everyone was not expecting. they were working on orchestration especially orchestration of containers across multiple hosts and the issues that come with it. Similar to docker but faster bc k8s gained adoption faster than docker. How was it adopted there other options. developers it was not easy these developers were working on things.6 months and they had to kill it because k8 came around. Now openshift is based on K8 and docker, etc. No there is a defacto standard of how containeraztion will look like. there are other components around it. bc K8s does not solver everything. There were solutions internally and the industry decided to adopt it, the traction was not just hype but also more a practical solution to the problem engineers were facing. 

problems now:
what happens with networking and storage i.e persistent volume , yea you can do it quickly on the host but how will you provide it as platform. There are solutions but this is something that will become monetized more standardized or value add from the different platforms 

networking: the solutions are quite complex like open switch. Docker has less layer makes it simple as the ecosystem grows are more things going to be added. Will it evolve to something that has 7 layers?



Resources:
https://www.youtube.com/watch?v=r1bDp3L57Sw