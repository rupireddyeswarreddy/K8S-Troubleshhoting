FROM ubuntu:latest

# Set the working directory in the image
WORKDIR /app

# Copy the files from the host file system to the image file system
#COPY . /app

# Install the necessary packages
RUN apt-get update && apt-get install -y python3 python3-pip

# Copy the files from the host file system to the image file system
COPY . /app

# Set environment variables
ENV NAME World

# Run a command to start the application and instead of app.py i gave app1.py for crashloopbackoff
CMD ["python3", "app.py"]
