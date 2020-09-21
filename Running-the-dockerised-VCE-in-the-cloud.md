Installing Docker on your own computer allows you to run containers locally. But you can also use the Docker command line to launch and run containers on a remote server using a cloud provider.


## Running Containers on Microsoft Azure Container Instances (ACI)

The Docker Desktop natively supports launching, running and managing containers using  [Azure Container Instances (ACI)](https://azure.microsoft.com/en-us/services/container-instances/) if you have a Microsoft Azure account. For a simple tutorial on running containers in this way, see this simple guide to [*Running a container in Microsoft Azure Container Instances (ACI) with Docker Desktop Edge*](https://www.docker.com/blog/running-a-container-in-aci-with-docker-desktop-edge/) (the command line support has [now moved to general availability](https://www.docker.com/blog/check-out-the-azure-cli-experience-now-available-in-desktop-stable/)). *At the moment, this requires a full blown Docker install, although there is a roadmap issue [here](https://github.com/docker/roadmap/issues/144) regarding a lite CLI that can run just the external launch commands and not require a full local Docker install.*

## Running Containers on Digital Ocean

From your own desktop, you can launch and manage servers on Digital Ocean by [installing the Digital Ocean command line tool (`doctl`)](https://www.digitalocean.com/docs/apis-clis/doctl/how-to/install/) and then launching the container either via `doctl` and or by configuring your local docker application to to use a previously launched remote server on Digital Ocean: [How to Use a Remote Docker Server on Digital Ocean to Speed Up Your Workflow](https://www.digitalocean.com/community/tutorials/how-to-use-a-remote-docker-server-to-speed-up-your-workflow).

Docker can also be installed into remote servers and then used via that server to run the a container. The instructions [here](https://blog.ouseful.info/2019/03/11/running-a-minimal-ou-customised-personal-jupyter-notebook-on-digital-ocean/) should provide enough clues to help you get started launching a server and running a container on Digital Ocean completely via your web browser.

> [Sign up for free Digital Ocean credit here [*affiliate link*]](https://m.do.co/c/0dc8918c828f))