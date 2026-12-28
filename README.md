# node-container-template

## Create the image
docker build -t imageName .

## Create the container and run it  + expose port
docker run -it --name containerName -p 3000:3000 imageName

## Go back to the container
docker start -ai containerName

## Copy the code outside
docker cp containerName:/app/. ./app
