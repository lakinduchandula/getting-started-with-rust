FROM mcr.microsoft.com/devcontainers/base:debian

RUN apt-get update \
    && apt-get install -y --no-install-recommends git-lfs jq \
    && rm -rf /var/lib/apt/lists/*
