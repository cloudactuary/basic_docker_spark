
# Installing Spark with 3 workers and Notebook node

Download inside `base/src` the version of spark `spark-4.1.1-bin-hadoop3.tgz` from `https://www.apache.org/dyn/closer.lua/spark/spark-4.1.1/spark-4.1.1-bin-hadoop3.tgz`

This image contains spark installation that will used inside all containers as spark master/worker and also in notebook container.
Notebook container update python enviroment to search packages first in spark folder and after that in local envirement.

Create base-image
```sh
docker build -t spark-base -f base/Dockerfile.base .
```

Start Spark master with notebook node
```sh
docker compose up --build --force-recreate -d
```
