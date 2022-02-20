
# Dockercraft Setup
An image that allows managing docker containers within the popular game Minecraft! [You can find the source here!](https://github.com/docker/dockercraft)

**Note!** This was done on my centos virtual machine as Minecraft cannot be run through wks or mgmt01. The steps are the same however regardless of OS.

***

# Steps

1. Ensure that your machine has an IP address and is set to the bridged mode in the VM settings. From there enter the command `docker pull gaetan/dockercraft`.

2. Ensure that the image is downloaded through the use of `docker images`.
	
3. Allow the port through the firewall through the use of `firewall-cmd –permanent -add-port=25565/tcp`. Make sure to reload the firewall! Now run the image and ensure that port 25565 is being used. The command used is `run -d -p 25565:25565 gaetan/dockercraft`. You can verify what ports are set through `firewall-cmd --list-ports`.	
	
4. Before continuing it's important to note that additional information can be added for further customization. This will change the “biome” the world will be set into, the default is grass plains but can be customized as shown here by including factors at the end of the run command. `gaetan/dockercraft <biome> <groundlevel> <sealevel> <finishers>'.
	
5. Now run the image and ensure that port 25565 is being used. The command used is `run -d -p 25565:25565 gaetan/dockercraft`. You can verify if it's all set up through `docker ps`.
	
6. Install Minecraft, this needs to be installed in a specific version (1.12 will do) so verify what version is being used through the launcher settings.

7. Within the multiplayer menu, enter the IP of the Docker server. The server name does not matter and if the default 25565 port is being used, then you do not need the port at the end.
	
8. Dockercraft should pop up with the official image and can be jumped into.
	
9. You will enter the world based on customization settings from step 4. Have Fun!

10. Containers will appear as big blue blocks that can be managed within the world.

# Video
**[Google Video link!](https://drive.google.com/file/d/1X1eOm7wfHzm-6w2rBBmTq0m2Vfzwow97/view?usp=sharing)**

![](https://github.com/docker/dockercraft/raw/master/docs/img/logo.png?raw=true)

	
	
