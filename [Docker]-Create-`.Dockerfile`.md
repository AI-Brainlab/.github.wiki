There is no hard rule on how to organize the `.Dockerfile` and that may create a problem for the team.
Here is a guideline on how to create `.Dockerfile` and some examples.

Docker image, in general, is a plain environment with minimal library. 
It is a good idea to search for the base image that gives you what you want.
Let's say we want `python 3.11.0`.

```dockerfile
FROM python:3.11.0
```

Now, by design, the image will be used to create a container (or a worker) that is assigned to do one thing. 
Thus, you will need to give it a command.
We could ask it to run `python main.py` whatever that `main.py` is.

```dockerfile
FROM python:3.11.0
CMD python main.py
```

This means after you build the image and run the container, it will run `python main.py`.
Once it is done executing the script, it will stop.

The other problem is the `locale` and `timezone`.
So the image is built with the configuration we want.

```dockerfile
FROM python:3.11.0

# https://vsupalov.com/docker-arg-env-variable-guide/
# https://bobcares.com/blog/debian_frontendnoninteractive-docker/
ARG DEBIAN_FRONTEND=noninteractive
# Timezone
ENV TZ="Asia/Bangkok"
RUN apt clean 
RUN apt update && apt upgrade -y
# Set timezone
RUN apt install -y tzdata
RUN ln -snf /usr/share/zoneinfo/$CONTAINER_TIMEZONE /etc/localtime && echo $CONTAINER_TIMEZONE > /etc/timezone

# Set locales
# https://leimao.github.io/blog/Docker-Locale/
RUN apt-get install -y locales
RUN sed -i -e 's/# en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen && \
    locale-gen
ENV LC_ALL en_US.UTF-8 
ENV LANG en_US.UTF-8  
ENV LANGUAGE en_US:en  

CMD python main.py
```

> `ARG` (argument) and `ENV` (environment) is a variable. 
> The difference is that `ARG` only lives during build time while `ENV` is embedded in the image.
> Here we `ARG DEBIAN_FRONTEND=noninteractive` to indicate that now we are in `non-interactive` mode (we can not answer/interact with the command during build). 
> Once the image is built, this `ARG DEBIAN_FRONTEND=noninteractive` no longer exists.
> This is different from the `ENV`. 
> `ENV TZ="Asia/Bangkok"` is set during build time (which is my decision, you can set/override it later).

There are some `Python`'s specific environments we want to set.

```dockerfile
FROM python:3.11.0

# https://vsupalov.com/docker-arg-env-variable-guide/
# https://bobcares.com/blog/debian_frontendnoninteractive-docker/
ARG DEBIAN_FRONTEND=noninteractive
# Timezone
ENV TZ="Asia/Bangkok"
RUN apt clean 
RUN apt update && apt upgrade -y
# Set timezone
RUN apt install -y tzdata
RUN ln -snf /usr/share/zoneinfo/$CONTAINER_TIMEZONE /etc/localtime && echo $CONTAINER_TIMEZONE > /etc/timezone

# Set locales
# https://leimao.github.io/blog/Docker-Locale/
RUN apt-get install -y locales
RUN sed -i -e 's/# en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen && \
    locale-gen
ENV LC_ALL en_US.UTF-8 
ENV LANG en_US.UTF-8  
ENV LANGUAGE en_US:en  

# set environment variables
ENV PYTHONDONTWRITEBYTECODE 1
ENV PYTHONUNBUFFERED 1

CMD python main.py
```

Then, for the final touch, we want to control/know which version this build is.
The building stage may not happen locally. 
In the early stage, you may think it is fine to build the image locally, but when the project gets big and the build/test may take a super long time to perform, it gets tedious really quickly.
So, we would like to embed the `BUILD_VERSION` into the image for debugging.
This is a parameter that defaults as `local` but can be overridden when we specify it.
This is how you do it.


```dockerfile
FROM python:3.11.0

ARG BUILD_VERSION=local
ENV BUILD_VERSION=${BUILD_VERSION}
...
```

To override, we can do `docker build --build-arg="BUILD_VERSION=v1.0.0" .`

Now, we want the image to start at a certain path.
The agreement in our organization is the `main.py` must be in `/src/app`.
Therefore, we start at `/src/app`

```dockerfile
FROM python:3.11.0

ARG BUILD_VERSION=local
ENV BUILD_VERSION=${BUILD_VERSION}

# set work directory
WORKDIR /src/app
...
```

Finally, in order for the image to run `main.py`, we need to copy the source code of our project into the image.
We did not copy all repositories into the image, only the source code.
The repository may look like this.

```
repository
  |- .Dockerfile
  |- src/
      |- main.py
```

So, the copy looks like this.

```dockerfile
FROM python:3.11.0

ARG BUILD_VERSION=local
ENV BUILD_VERSION=${BUILD_VERSION}

# set work directory
WORKDIR /src/app

...

# copy project
COPY ./src /src/app
CMD python main.py
```

We have to consider what is needed for the project to run (dependencies).
It may need `apt` or `pip` packages.
It may need some `model.pth`.
If we add them now in the `.Dockerfile`, all of them will be embedded into the image.
This means anyone who has the image will have access to the `model.pth`.
So here you have to decide what you want to include in the image.
It is both privacy/secret management and image size optimization.
Anyhow, the cache that we create during the build from those `apt` and `pip` installations can be cleaned.
I usually do that at the end.


```dockerfile
FROM python:3.11.0

ARG BUILD_VERSION=local
ENV BUILD_VERSION=${BUILD_VERSION}

# set work directory
WORKDIR /src/app

...

# some apt install
RUN apt install -y vim git htop
# some pip install
RUN pip install numpy

# copy project
COPY ./src /src/app

# clean apt cache
RUN apt-get clean && rm -rf /var/lib/apt/lists/*
# clean pip cache
RUN pip cache purge
CMD python main.py
```

So here is the final `.Dockerfile` file. 



```dockerfile
FROM python:3.11.0

ARG BUILD_VERSION=local
ENV BUILD_VERSION=${BUILD_VERSION}

# set work directory
WORKDIR /src/app


# https://vsupalov.com/docker-arg-env-variable-guide/
# https://bobcares.com/blog/debian_frontendnoninteractive-docker/
ARG DEBIAN_FRONTEND=noninteractive
# Timezone
ENV TZ="Asia/Bangkok"
RUN apt clean 
RUN apt update && apt upgrade -y
# Set timezone
RUN apt install -y tzdata
RUN ln -snf /usr/share/zoneinfo/$CONTAINER_TIMEZONE /etc/localtime && echo $CONTAINER_TIMEZONE > /etc/timezone

# Set locales
# https://leimao.github.io/blog/Docker-Locale/
RUN apt-get install -y locales
RUN sed -i -e 's/# en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen && \
    locale-gen
ENV LC_ALL en_US.UTF-8 
ENV LANG en_US.UTF-8  
ENV LANGUAGE en_US:en  

# set environment variables
ENV PYTHONDONTWRITEBYTECODE 1
ENV PYTHONUNBUFFERED 1

# some apt install
RUN apt install -y vim git htop
# some pip install
RUN pip install numpy

# copy project
COPY ./src /src/app

# clean apt cache
RUN apt-get clean && rm -rf /var/lib/apt/lists/*
# clean pip cache
RUN pip cache purge
CMD python main.py
```

You can use this as a stater point for the image you want to create/customize.
Don't be afraid of tinkering with this.

