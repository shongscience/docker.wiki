## Nvidia Rapids Docker Images

* rapidai/base:latest <br>
https://hub.docker.com/r/rapidsai/base

* rapidai/notebooks:latest <br>
https://hub.docker.com/r/rapidsai/notebooks


## Dockerfile 
* Check your `cuda` version first 
```shell
# Start from the specified NVIDIA RAPIDS AI Notebooks image.
# This image includes JupyterLab, all RAPIDS libraries, and many common data science tools.
FROM rapidsai/notebooks:25.10a-cuda12.0-py3.11

# Set a working directory inside the container.
WORKDIR /app

# Install additional Python libraries (numpy, scipy, astropy).
# The --no-cache-dir flag is used to keep the final image size smaller.
RUN pip install --no-cache-dir numpy scipy astropy
# Run the below if you try to use google cloud bucket
#RUN pip install --no-cache-dir numpy scipy astropy fsspec gcsfs
```

## Docker Build
```bash
shong@spark00:~/work/build-docker/rapids$ docker build -t my-rapids-test:latest .
```
```bash
shong@spark00:~/work/build-docker/rapids$ docker images
REPOSITORY                TAG                       IMAGE ID       CREATED          SIZE
my-rapids-test            latest                    41148d243265   14 seconds ago   11.9GB
rapidsai/notebooks        25.10a-cuda12.0-py3.11    5440d8c31c19   19 hours ago     11.8GB
myptgpu/cuda-jupyterlab   2.0                       97a859a744ff   12 months ago    12.7GB
nvidia/cuda               12.3.2-base-ubuntu22.04   6d60897aa3d4   18 months ago    243MB
hello-world               latest                    d2c94e258dcb   2 years ago      13.3kB
```

## Run and Enjoy!

```bash
#!/bin/bash
docker run -it -p 8899:8888 -h myrapids --name myrapids -v /home/shong/work/dockerworkdir/rapids:/app --gpus all my-rapids-test:latest
```
with appropriate port forwardings, 
```bash
alias xportrapids='ssh -N -L 8899:localhost:8899 shong@210.219.??.?? -p 7774'
```

>In my case, the Docker container's port 8888 is mapped to the host machine's port 8899, which is then forwarded to your local system using an SSH tunnel.

Quick tutorial: [https://github.com/shongscience/docker/blob/main/rapids/tutorial/notebooks/tutorial-test-cupy.ipynb](https://github.com/shongscience/docker/blob/main/rapids/tutorial/notebooks/tutorial-test-cupy.ipynb)
