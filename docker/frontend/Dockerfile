# Use Node 20 as base image
FROM node:20-alpine

# Set working directory
WORKDIR /app

# Copy package.json
COPY frontend/package.json .

# Create a minimal package-lock.json if it doesn't exist
RUN touch package-lock.json

# Install dependencies (try with --legacy-peer-deps to avoid compatibility issues)
RUN npm install --legacy-peer-deps --production || npm install --production

# Copy the rest of the application code
COPY frontend/ .

# Install any missing dependencies quietly
RUN npm install --legacy-peer-deps || npm install

# Expose port
EXPOSE 3000

# Start the application in development mode
CMD ["npm", "run", "dev"]