## Objective
* Set up my Student Wiki Page in the course repo.
* Start my course Journal.
* Add links to my wiki and repo in main Student Wiki Page.
* Install docker and create a new image and container.

## Process
* Set up my Student Wiki Page.
  * Submitted an issue in the Student Wiki repo. After the invitation, wrote down some basic 
    information in my student wiki to get started.
* Start my Course Journal
  * As you can see, I am starting my journal with my first entry (Initial setup)
* Added links to my wiki and repo to the main student wiki page
* Downloaded and installed docker
  * sudo apt update
  * sudo apt install docker.io
* Create docker Image.
  * git clone the course repository to get the docker file.
  * sudo docker build ./ (Use this command in the directory with the dockerfile).
* Create container.
  * docker create --name sean_container_test -p 80:80 bioconductor/release_core2:R3.6.0_Bioc3.9
  * I dont really know what the 80:80 is. Only have an idea that its a docker port, but I googled and it told me to do 80:80. 

## Conclusion
Ready to start the course and learned the basics of docker.