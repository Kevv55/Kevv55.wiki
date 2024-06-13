```
FROM BASE_IMAGE (can be python:3.9, Node:21)

WORKDIR /app (the working directory)
(Installing the dependencies needed to run the program)
(In node we take the package.json file)
COPY requirements.txt

RUN pip install -no-cache-dir -r requirements.txt

COPY . . (Copying the source code)

EXPOSE 5100 (exposing the 5100 port)

CMD ["python", "app.py"] (commands needed to run the app)
```
You can also copy the different images using the COPY command

Create a Dockerfile with no extension and put the following
```
# Start your image with a node base image
FROM node:18-alpine

# The /app directory should act as the main application directory
WORKDIR /app

# Copy the app package and package-lock.json file
COPY package*.json ./

# Copy local directories to the current local directory of our docker image (/app)
COPY ./src ./src
COPY ./public ./public

# Install node packages, install serve, build the app, and remove dependencies at the end
RUN npm install \
    && npm install -g serve \
    && npm run build \
    && rm -fr node_modules

EXPOSE 3000

# Start the app using serve command
CMD [ "serve", "-s", "build" ]
```

In the CLI type in. Don't forget to put to the dot at the end so it knows to build from the current directory.
```
docker build -t welcome-to-docker .
```

The -t flag tags your image with a name. (welcome-to-docker in this case). And the . lets Docker know where it can find the Dockerfile.

# To run a container from the terminal
```
docker run --rm -d -p 5100:5100/tcp background-remover:latest 
```