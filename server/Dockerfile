# Use the official Node.js 20 image based on Alpine Linux
# (Alpine is a minimal Linux distribution that makes the image smaller and faster.)
FROM node:20-alpine

# Set the working directory inside the container to /app
# All subsequent commands will run inside this folder
WORKDIR /app

# Copy package.json and package-lock.json first
# This helps Docker cache "npm install" and skip reinstalling dependencies
# if only the source code changes but dependencies remain the same
COPY package*.json ./

# Install project dependencies defined in package.json
RUN npm install

# Copy the rest of the application source code into the container
COPY . .

# Expose port 5000 so the app can be accessed outside the container
EXPOSE 5000

# Default command: start the Node.js app by running server.js
CMD ["node", "server.js"]