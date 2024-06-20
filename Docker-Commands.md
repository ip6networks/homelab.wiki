### Create simple interactive ubuntu docker from official image
`docker pull ubuntu
docker run -it ubuntu`

### Attach existing container
`docker attach container ID`

### Build an image, -t is tagging the image with a name, . is pwd
docker build -t ansibleimage .