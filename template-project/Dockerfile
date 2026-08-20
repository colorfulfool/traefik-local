# Example Dockerfile for the template project. Adjust to your stack.
FROM node:22-alpine

WORKDIR /app

# Receive secrets as Docker build secrets (referenced with --mount=type=secret)
# so they never end up in image config. Reads compose `secrets` entries.
# RUN --mount=type=secret,id=npm_token \
#     if [ -s /run/secrets/npm_token ]; then \
#         printf '@myorg:registry=https://npm.pkg.github.com/\n//npm.pkg.github.com/:_authToken=%s\n' \
#             "$(cat /run/secrets/npm_token)" > .npmrc; \
#     fi && npm ci && rm -f .npmrc

COPY package*.json ./
RUN npm ci

COPY . .

CMD ["npm", "run", "dev"]