Eric has started building some docker images that are stored on Docker Hub. The Dockerfiles (instructions on how to build the images) are stored in a DMWM repository: https://github.com/dmwm/Docker

To modify or rebuild these images, just check out the repository, cd into one of the directories and:

docker build .; docker tag `docker images -q | head -1` [your label]

which just gives you an easy way to refer to the image later.