FROM node:26.15.1-bookworm-slim

RUN apt-get update \
 && apt-get install -y --no-install-recommends git openssh-client ca-certificates procps \
 && rm -rf /var/lib/apt/lists/*

RUN npm install -g @nestjs/cli

# permite que o volume de node_modules pertença ao usuário node
RUN mkdir -p /workspace/node_modules && chown -R node:node /workspace

USER node
WORKDIR /workspace
