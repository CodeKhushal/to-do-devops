# base image node version 20 will be pre-installed on a linux OS
FROM node:20-alpine

# working directory inside container, where we store our code (not on the local machine)
WORKDIR /app

# copy all the content of package.json to ./
COPY package*.json ./

# run command npm install to install all the dependencies inside the docker image
RUN npm install

# copy everything each code in the app
COPY  . .

# expose port 5000 which my app is going to use
EXPOSE 5000

# run the app executable by node server.js using cmd to start the server (entry point)
CMD ["node", "server.js"]