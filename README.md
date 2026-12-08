# shapespyer Workshop

[![ci](https://github.com/ccpbiosim/shapespyer-workshop/actions/workflows/build.yaml/badge.svg?branch=main)](https://github.com/ccpbiosim/shapespyer-workshop/actions/workflows/build.yaml)
[![latest](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fccpbiosim.github.io%2Fassets.json&query=%24.containers.shapespyer-workshop.latest&labelColor=grey&logo=github&logoColor=white&label=latest&color=purple)](https://github.com/ccpbiosim/shapespyer-workshop/pkgs/container/shapespyer-workshop)
[![issues](https://img.shields.io/github/issues/ccpbiosim/shapespyer-workshop?logo=github&labelColor=grey)](https://github.com/CCPBioSim/shapespyer-workshop/issues)
[![pr](https://img.shields.io/github/issues-pr/ccpbiosim/shapespyer-workshop?logo=github&labelColor=grey)](https://github.com/CCPBioSim/shapespyer-workshop/pulls)

This workshop source repository contains the build recipe for a docker container derived from the CCPBioSim JupyterHub image. This container adds the necessary software packages and notebook content to form a deployable course container.

## How to Use

This training course is deployed on the [CCPBioSim](www.ccpbiosim.org/training) website via our cloud infrastructure, however you can deploy on your own machine with docker.

Pull the container from our repository::

    docker pull ghcr.io/ccpbiosim/shapespyer-workshop:latest

In our containers we are using the JupyterHub default port 8888, so you should
forward this port when deploying locally::

    docker run -p 8888:8888 ghcr.io/ccpbiosim/shapespyer-workshop:latest

## Authors

Workshop Content Authors:

- Ales Kutsepau
- Valeria Losasso
- Andrey Brukhno

## Contact

Please direct all comments and queries to [Ales Kutsepau](mailto:ales.kutsepau@ess.eu), [Valeria Losasso](mailto:valeria.losasso@stfc.ac.uk), [Andrey Brukhno](mailto:andrey.brukhno@stfc.ac.uk).