FROM mcr.microsoft.com/devcontainers/python:1-3.12-bookworm

# Install the course libraries while the image is built, so they are in place before
# JupyterLab or VS Code can open. Installed for the codespace user, where JupyterLab
# (added by the python feature in devcontainer.json) also lives.
COPY requirements.txt /tmp/course-requirements.txt
USER vscode
RUN pip install --user --no-cache-dir -r /tmp/course-requirements.txt
USER root
