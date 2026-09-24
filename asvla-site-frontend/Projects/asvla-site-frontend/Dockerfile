# Pinned to the host's bun (`packageManager` in package.json): bun rewrites
# yarn.lock on every install and each version groups peer ranges differently,
# so a floating tag makes the container and the host ping-pong the lockfile.
FROM oven/bun:1.4.0-alpine
# next.config.js derives the Sentry release via `git rev-parse HEAD`, so both the
# dev server and Storybook fail to load their config without a git binary. The repo
# is bind-mounted from the host, so mark it safe despite the uid mismatch.
#
# npm is never used to install anything here — bun is the installer. Storybook 10
# picks a package manager by lockfile and bun's `print = "yarn"` (bunfig.toml)
# keeps a yarn.lock next to bun.lock; yarn.lock is checked first, so detection
# lands on yarn, finds no yarn binary, and throws "Unable to find a usable package
# manager within NPM, PNPM, Yarn and Yarn 2". An npm binary is the last-resort
# fallback in that detection, so installing it is what lets Storybook boot.
RUN apk add --no-cache git npm && git config --system --add safe.directory /app
WORKDIR /app
COPY package.json bun.lock ./
RUN --mount=type=secret,id=npm_token \
    if [ -s /run/secrets/npm_token ]; then printf '@asvla:registry=https://npm.pkg.github.com/\n//npm.pkg.github.com/:_authToken=%s\n' "$(cat /run/secrets/npm_token)" > .npmrc; fi && \
    bun install && \
    rm -f .npmrc
COPY . .
EXPOSE 3000
CMD ["bun", "run", "dev"]