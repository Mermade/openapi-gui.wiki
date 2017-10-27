# Docker support

You may (if you wish) run openapi-gui inside a Docker container (though this, and running `npm install`) are **not** necessary - you can simply point a web browser at a local copy of `index.html`.

Here's a sample `Dockerfile` to get you started:

```Dockerfile
FROM node:alpine
LABEL maintainer="mike.ralphson@gmail.com" description="Visual editor for OpenAPI definitions"
COPY . /app
WORKDIR /app
ENV NODE_ENV=production
RUN npm config set cache /tmp && npm i && rm -rf /tmp/*
EXPOSE 3000
CMD node openapi-gui
```

and a `.dockerignore`

```.gitignore
node_modules/
.git/
js/vue.js
```