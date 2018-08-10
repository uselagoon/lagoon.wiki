anything cool that goes into a Dockerfile

### Different RUN command based on Branch
HINT: this is not really good practice, it's best if your Dockerfiles generate the same Image no matter which Branch it is currently running. Because you have a better ability to debug and you can use Image Layer caching much better. But if you really want, here you go:

```
ARG LAGOON_GIT_BRANCH=undefined
ENV LAGOON_GIT_BRANCH ${LAGOON_GIT_BRANCH}
RUN if [ "$LAGOON_GIT_BRANCH" = "master" ]; then \
      npm run build-production; \
    else \
      npm run build-staging; \
    fi
```