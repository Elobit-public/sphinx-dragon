FROM ghcr.io/elobit-public/sphinx_dragon:latest

# Set the shell to bash with strict error handling
# -e: Exit immediately if a command exits with a non-zero status.
# -u: Treat unset variables as an error when substituting.
# -x: Print commands and their arguments as they are executed.
# -o pipefail: Return the exit status of the last command in the pipeline that failed.
SHELL ["/bin/bash","-euxo", "pipefail","-c"]

# Set default user to "ubuntu"
USER ubuntu

CMD [ "/bin/bash" ]