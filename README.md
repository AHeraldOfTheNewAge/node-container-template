# node-container-template

## Create the image
docker build -t imageName .

## Create the container and run it
docker run -it --name containerName imageName

## Go back to the container
docker start -ai containerName

## Copy the code outside
docker cp containerName:/app/. ./app
