## Nvidia Rapids Docker Images

* rapidai/base:latest
https://hub.docker.com/r/rapidsai/base

* rapidai/notebooks:latest
https://hub.docker.com/r/rapidsai/notebooks


## Dockerfile 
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
> Check your `cuda` version

## Docker Build

## Run and Enjoy 