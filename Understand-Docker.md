Note: This notes is compiled after going through several articles, tutorials and I tried to put it in a meaningful way so that a Java programmer can adapt to it easily. References to original article are provided along the way. Also Audience is expected to know about Virtualization and VMs.

# Container vs VM:

Linux containers are self-contained execution environments -- with their own, isolated CPU, memory, block I/O, and network resources -- that share the kernel of the host operating system. The result is something that feels like a virtual machine, but sheds all the weight and startup overhead of a guest operating system.

![Docker vs VM](https://github.com/yelurinaveen/ContainerCoreAPI/blob/master/src/main/resources/images/docker.png)

In a large-scale system, running VMs would mean you are probably running many duplicate instances of the same OS and many redundant boot volumes. Because containers are more streamlined and lightweight compared to VMs, you may be able to run more containers than VMs on the same hardware.

Containers decouple applications from operating systems, which means that users can have a clean and minimal Linux operating system and run everything else in one or more isolated container.Also, because the operating system is abstracted away from containers, you can move a container across any Linux server that supports the container runtime environment.

## Ok then what is Docker?

Simply put together Docker is a utility that can efficiently create, ship, and run containers. And going forward the words Docker and Container is interchangeable.

## Advantages of Dockerizing your App:

* It can get more applications running on the same hardware than other technologies

* it makes it easy for developers to quickly create, ready-to-run containerized applications

* it makes managing and deploying applications much easier

**References:**

http://www.zdnet.com/article/what-is-docker-and-why-is-it-so-darn-popular/
http://www.infoworld.com/article/3072929/linux/containers-101-linux-containers-and-docker-explained.html






