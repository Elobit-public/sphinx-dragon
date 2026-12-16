FROM ubuntu:26.04

# Set the shell to bash with strict error handling
# -e: Exit immediately if a command exits with a non-zero status.
# -u: Treat unset variables as an error when substituting.
# -x: Print commands and their arguments as they are executed.
# -o pipefail: Return the exit status of the last command in the pipeline that failed.
SHELL ["/bin/bash","-euxo", "pipefail","-c"]

# Set the working directory
WORKDIR /workdir

# Supress GUI for installation Wizards
ENV DEBIAN_FRONTEND=noninteractive

# Set the locale to UTF-8 to avoid Sphinx locale errors
ENV LANG=C.UTF-8
ENV LC_ALL=C.UTF-8


ARG PYTHON_VERSION=3.14

# Install dependencies for Sphinx and other tools
RUN apt-get update && apt-get install -y \
    python${PYTHON_VERSION} \    
    python${PYTHON_VERSION}-venv \
    python${PYTHON_VERSION}-pip \
    git \

#Create a virtual environment for Python 
RUN python3 -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

COPY .devcontainer/container/requirements.txt /tmp/requirements.txt
RUN pip3 install --no-cache-dir -r /tmp/requirements.txt

