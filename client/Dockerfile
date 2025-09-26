# Use the official lightweight Node.js 20 image based on Alpine Linux.
# (Alpine is minimal Linux distribution that makes the image smaller and faster.)
FROM node:20-alpine

# Set the working directory inside the container to /app.
# All following commands will run inside this folder.
WORKDIR /app

# Copy only package.json and package-lock.json first.
# This helps Docker cache "npm install" and avoid reinstalling dependencies
# if source code changes but dependencies do not.
COPY package*.json ./

# Install project dependencies.
RUN npm install

# Copy the rest of the application code into the container.
# (We do this after installing dependencies to take advantage of Docker caching.)
COPY . .

# Build the application (e.g., Vite/React build).
RUN npm run build

# Expose port 5173 so the application can be accessed from outside the container.
EXPOSE 5173

# Define the default command that will run when the container starts.
# In this case, it starts the preview server for the built app.
CMD ["npm", "run", "preview"]