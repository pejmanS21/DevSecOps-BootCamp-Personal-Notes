1. Specify version
2. Use smaller image
3. Use multi-stage images to avoid unnecessary files in final image
4. Use rootless docker image

```dockerfile
FROM python:3.11-slim-bookworm

# Set environment variables
ENV PYTHONDONTWRITEBYTECODE=1 \
	PYTHONUNBUFFERED=1 \
	POETRY_HOME="/opt/poetry" \
	POETRY_VIRTUALENVS_IN_PROJECT=true \
	POETRY_NO_INTERACTION=1

# Install system dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
	curl \
	nano \
	tree \
    zsh \
    git \
	&& rm -rf /var/lib/apt/lists/*

# Install Poetry
RUN curl -sSL https://install.python-poetry.org | python3 -

# Add Poetry to PATH
ENV PATH="$POETRY_HOME/bin:$PATH"

# Create a non-root user
RUN useradd -m -s /usr/bin/zsh debian

# Install Oh My Zsh for debian
RUN su - debian -c 'sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"'

# Set the working directory
WORKDIR /home/debian

# Change ownership of the working directory
RUN chown debian:debian /home/debian

# Switch to non-root user
USER debian

# Set Zsh as the default shell
SHELL ["/usr/bin/zsh", "-c"]

# Set the default command
CMD ["/usr/bin/zsh"]

```
