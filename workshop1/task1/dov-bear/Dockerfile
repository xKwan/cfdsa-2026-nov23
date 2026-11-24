# Run this file using
# docker build -t day01-fortune .

# First line is always the runtime
FROM node:26.13.1

# Define how to build the application
# Create a directory for my app
# mkdir /app
WORKDIR /app

# Below is in /app
COPY javascript/package.json .
COPY javascript/package-lock.json .
COPY javascript/main.js .
COPY javascript/public public
COPY javascript/views views

# Reinstall the dependencies
RUN npm i

# We have installed the dependencies
####################################################
## How to run the application
ENV PORT="5000"
ENV INSTANCE_NAME="mydovbear"
ENV INSTANCE_HASH="hashbrownbear"

# What ports the container need to open
EXPOSE ${PORT}

# How to run the application
# Specify the shell to run this
SHELL [ "/bin/sh", "-c" ]
# Command to run the app
ENTRYPOINT node main.js

## Essentially: /bin/sh -c "node main.js"
