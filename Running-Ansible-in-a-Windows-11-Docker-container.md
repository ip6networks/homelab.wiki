Running Ansible in a Windows 11 container can be achieved by using a Docker container with an Ubuntu image where Ansible is installed. Here's how you can set up and run Ansible in a Docker container on Windows 11:

### Prerequisites

1. **Docker Desktop:** Ensure Docker Desktop is installed and running on your Windows 11 system.
   - [Download Docker Desktop](https://www.docker.com/products/docker-desktop)

### Step-by-Step Guide

#### Step 1: Install Docker Desktop

1. **Download Docker Desktop:**
   - Go to the Docker Desktop website and download the installer for Windows.

2. **Install Docker Desktop:**
   - Run the installer and follow the on-screen instructions to complete the installation.

3. **Start Docker Desktop:**
   - Launch Docker Desktop from the Start menu and ensure it is running. You should see the Docker icon in the system tray.

#### Step 2: Create a Dockerfile for Ansible

1. **Create a Working Directory:**
   - Open a terminal (PowerShell or Command Prompt) and create a new directory for your Docker setup:
     ```powershell
     mkdir AnsibleDocker
     cd AnsibleDocker
     ```

2. **Create a Dockerfile:**
   - In your working directory, create a file named `Dockerfile` with the following content:
     ```Dockerfile
     # Use the latest stable Ubuntu LTS as base image
       FROM ubuntu:22.04

     # Set environment variables to non-interactive to avoid prompts
     ENV DEBIAN_FRONTEND=noninteractive

     # Install system packages and dependencies
     RUN apt-get update && apt-get install -y --no-install-recommends \
       python3 \
       python3-pip \
       ssh \
       sudo \
       curl \
       gnupg2 \
       ca-certificates \
       && apt-get clean \
       && rm -rf /var/lib/apt/lists/*

     # Install Ansible
      RUN pip3 install --no-cache-dir ansible

     # Install pyvmomi for VMware vSphere API interaction
      RUN pip3 install --no-cache-dir pyvmomi

     # Security best practices: create a non-root user
      RUN useradd -ms /bin/bash ansibleuser && \
      echo 'ansibleuser ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers

     # Set working directory
      WORKDIR /ansible

     # Switch to non-root user
      USER ansibleuser

     # Copy the entrypoint script (optional) to the working directory
     # COPY entrypoint.sh /ansible/entrypoint.sh
     # RUN chmod +x /ansible/entrypoint.sh

     # Define the default command
      CMD ["bash"]
     ```

#### Step 3: Build and Run the Docker Container

1. **Build the Docker Image:**
   - In your terminal, navigate to your working directory and run the following command to build the Docker image:
     ```powershell
     docker build -t ansible-container .
     ```

2. **Run the Docker Container:**
   - Once the image is built, run a container using the following command:
     ```powershell
     docker run -it --name my-ansible-container -v ${PWD}:/ansible ansible-ubuntu-esxi
     ```

   - This command runs a new container from the ansible-ubuntu-esxi image with interactive terminal access and mounts the current host directory to /ansible inside the container.

#### Step 4: Verify Ansible Installation

1. **Check Ansible Version:**
   - To verify that Ansible is installed correctly in the container, you can run:
     ```powershell
     docker run --rm ansible-container ansible --version
     ```

