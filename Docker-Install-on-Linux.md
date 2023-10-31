
**In order for you to be able to use containers together with Docker, you need to follow some steps:**

First you must have an environment configured with the Linux operating system. In this example, the UBUNTU 22 version was used. To check which version it is, use the command "cat /etc/os-release".

With an accessible and running Linux environment, start with the update commands.

**sudo apt update**

**sudo apt upgrade**

Finishing the updates automatically (You need to be connected to the internet) follow the steps below, fulfilling the basic requirements, with the following commands:

**sudo apt-get install curl apt-transport-https ca-certificates software-properties-common**


After installing the requirements, add the DOCKER repositories and the GPG key (Encryption Key).

**curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -**


To add the repository, use the command:


**sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"**


After execution, update the repository.


**sudo apt update**


To validate the repository you are using, check with the command below:


**apt-cache policy docker-ce**


The command above will show the DOCKER repository, instead of the default Ubuntu directory, which will appear like this:


**docker-ce:**

    **Installed: (none)**

    **Candidate: 16.04.1~ce~4-0~ubuntu**

    **Version table:**

        **16.04.1~ce~4-0~ubuntu 500**

             **500 https://download.docker.com/linux/ubuntubionic/stableamd64packages**

Now with the repositories available, we will carry out the DOCKER installation commands. Use the command below:


**sudo apt install docker-ce**


After installation check with the status command:


**sudo systemctl status docker**


Done. Easy, right?

Next time, we'll know how to use it ;)