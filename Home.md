In an interview given to Jetstack, Alex Drahon, an EMEA Cloud Architect, RedHat, talks about how there were no containers to package your app before Docker. He further mentions that before Docker, "there was Open Shift, it is a platform as a service solution designed for enterprises that wanted to deploy or build a pass in their internal infrastructure similar to Roku. Past projects have been designed around the developer experience with the idea that you choose components most of the time is going to be languages, framework, back-end databases sometimes messaging frameworks these were the requirements for the app. Then you bring your code and your data and you run that on a slice of a server that's the general idea." (Meetupvideo, 2015)

You don't need to worry about managing that stuff you take your slice, and you check your requirement to push your code and that's it.

this is the slice of the system for open shift or other platforms as a service projects was a container, kind of a container, at the time they build it there was not anything like docker. Even alexa was ready for that. They implemented it based on several tech that were available in the Linux world. it was a unique order of people that work with that. Is not really one piece of tech is several things. first is the 

### containment for a resource point of view 

you give a slice, you want different users different projects to have only part of this environment and not everything so you contain a project or an application to an amount of memory an amount of CPU time this was achieved with C GROUPS, which what an everybody uses in the Linux world for that. Then you need a level of separation of resources because you are in the same environment so things like networking the application wants to have possibly an IP address give the illusion to the application that it is running on the server this was achieved with name spaces,

what is name space?
If in my container if I'm route does not mean I'm route in other container in the host. Is just about hiding global resources 

security aspect of it:

Resources:
https://www.youtube.com/watch?v=r1bDp3L57Sw