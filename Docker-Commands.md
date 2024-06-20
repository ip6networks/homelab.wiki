### Create simple interactive ubuntu docker from official image
`docker pull ubuntu
docker run -it ubuntu`

### Build an image, -t is tagging the image with a name, . is pwd
`docker build -t ansibleimage .`

### Run Ubuntu Container in interactive mode
`docker run -it ansibleimage`

### Attach existing container
`docker attach container ID`

### Show running docker containers and show all containers
`docker ps
docker ps -a`


### Show docker images
`docker images`









