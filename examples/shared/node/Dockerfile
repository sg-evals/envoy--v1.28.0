FROM node:26.3-bullseye-slim@sha256:21a8644a91de29482126d1290cbe17cbf879e8dc9a18c00888af4e0e9b62dc82 as node-base


FROM node-base as node-http-auth
ARG NODE_APP=.
ARG NODE_APP_NAME=http-service/server
# Add an env to save ARG
ENV NODE_APP_PATH "/app/${NODE_APP_NAME}"
COPY "$NODE_APP" /app
# Dont use exec form to interpolate correctly
CMD node $NODE_APP_PATH
