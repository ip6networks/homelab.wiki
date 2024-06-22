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
