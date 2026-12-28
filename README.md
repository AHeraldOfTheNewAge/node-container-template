# node-container-template
This is a template git repo specifically made to do node stuff inside a container.. so the host device stays clean(and secure?) of packages and all..

## Create the image
docker build -t imageName .

## Create the container and run it  + expose port
docker run -it --name containerName -p 3000:3000 imageName

## Go back to the container
docker start -ai containerName

## Copy the code outside
docker cp containerName:/app/. ./app
