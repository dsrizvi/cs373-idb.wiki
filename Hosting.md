##Rackspace
We are using Rackspace to host the application. Rackspace is a dedicated and managed cloud computing service based in San Antonio, Texas. 

##Setup
The setup for the server goes as such:

1. Sign up for Carina account at https://getcarina.com/
2. Download access files, go to the directory and run ```source docker.env```. This will populate the needed environment  variables to configure docker to where it deploys the container to Carina rather than locally.
3. Build the image with ```docker-compose build``` and then deploy to Carina by running ```docker-compose up```.
4. Enjoy!


###Carina
We are specifically using Carina, a hosted Docker service provided by Rackspace. Carina provides a no infrastructure hosted container environment, where users no longer worry about building, managing, and updating their container environment. Carina is a hosted service that helps deploying dockers to production servers with static IP addresses using Docker Compose and Docker Swarm.

###Docker
Docker on its own is a tool that containerizes applications by isolating a virtual environment. A Docker container shares a kernel with the host OS and with other containers. Other than that, the container is completely isolated from everything else, at least by default. Therefore, Docker is a great sandbox for development, testing, experimentation. But Docker's abilities as a sandbox barely scratch the surface of its capabilities and usefulness.

Compared to Virtual Machines, dockers are a light-weight, fully contained environments without simulating low level instructions on their own. Docker Compose is the tool that then takes the Docker image that is built, having the full environment, and links multiple images together on virtual networks. This creates an automated process rather than taking individual docker instances and manually individually linking them together. 

Docker Swarm is the final component that allows multiple docker instances to be aggregated together as to be indistinguishable from a single better performing instance. Docker Swarm is native clustering for Docker. It turns a pool of Docker hosts into a single, virtual host. Swarm serves the standard Docker API, so any tool which already communicates with a Docker daemon can use Swarm to transparently scale to multiple hosts.

###Namecheap
Rackspace gives us static IP addresses, implying the IP address won't change if the server were to restart, the IP address is still not an readily remembered route to a website. Then, it's also is not very flexible--for example, in the case that you want the path to conditionally direct to different servers for load balancing or simply change the ip address that is being served on. Namecheap solves this problem as a domain name registrar. A domain name registrar must be accredited by a generic top-level domain registry and/or a country code top-level domain registry. A domain registrar allows you to buy and register a unique path that is more easily recognizable than an IP address. Via routing services like Namecheap, a DNS record is created that causes the given URL to direct to an IP address that is specified.