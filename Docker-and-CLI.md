
```
# Set the base image
FROM alpine
# Dockerfile author / maintainer
MAINTAINER Etienne Delay <etienne.delay@cirad.fr>

# Update software repository
# and install dependencies
run dpkg --add-architecture i386
run apt-get update && apt-get install -y curl unzip libx11-6:i386 libgl1-mesa-glx:i386 libfontconfig1:i386 libssl1.0.0:i386 libcairo2:i386

RUN mkdir cormas && cd cormas
RUN curl https://get.pharo.org | bash
RUN ./pharo Pharo.image config http://ss3.gemstone.com/ss/Cormas --install=development

```

## TODO
* Remove ubuntu and use [Alpine](https://hub.docker.com/_/alpine/)