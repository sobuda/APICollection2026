# Use the official Node.js 16 image as the base image
FROM node:20

# Set the working directory in the container(linux)
WORKDIR /app


# Install Newman globally
RUN npm install -g newman

#Install Newman html report
RUN npm install -g newman-reporter-html newman-reporter-htmlextra

#Create results directory
RUN mkdir -p /app/results


# Copy your Postman collection and environment files to the working directory
COPY RestfulBooker.json /app/
COPY RestBookEnv.json /app/

# Set the command to run Newman and execute your Postman collection
CMD ["newman", "run", "RestfulBooker.json", "-e", "RestBookEnv.json","-r","cli,htmlextra","--verbose", "--reporter-htmlextra-export", "/app/results/restful.html"]
