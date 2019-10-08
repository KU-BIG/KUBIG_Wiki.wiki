## Reference

[How to setup Docker and Nvidia-Docker 2.0 on Ubuntu 18.04](https://cnvrg.io/how-to-setup-docker-and-nvidia-docker-2-0-on-ubuntu-18-04/)

[After pip 10 upgrade on pyenv "ImportError: cannot import name 'main'"](https://github.com/pypa/pip/issues/5240)

## Run nvidia Container

    sudo docker run --runtime=nvidia -it --rm nvidia/cuda:9.0-base


## Run kubig:gpu Container

    sudo docker run --runtime=nvidia -it --rm -p 9999:9999 -v ~:/home hyeon95y/kubig:gpu
