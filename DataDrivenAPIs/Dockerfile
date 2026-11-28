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
COPY DataDrivenAPIs.postman_collection.json .
COPY GoRestEnv.json .
COPY users.csv .

# Set the command to run Newman and execute your Postman collection
CMD ["newman", "run", "DataDrivenAPIs.postman_collection.json", "-e", "GoRestEnv.json", "-d", "users.csv", "-r", "cli,json,html,htmlextra", "--reporter-htmlextra-export","/app/results/datadriven.html"]
