## To install Redis on a Debian 11 system, you can follow these steps:

Update the package manager's package index by running the following command:
```
sudo apt update
```
Install the Redis package by running the following command:
```
sudo apt install redis-server
```
After the installation is complete, the Redis server should be automatically started. You can verify that the Redis server is running by checking the status of the redis-server service:
```
sudo systemctl status redis-server
```
If the Redis server is not running, you can start it manually by running the following command:
```
sudo systemctl start redis-server
```
To make sure that the Redis server starts automatically when the system boots up, you can enable the redis-server service:
```
sudo systemctl enable redis-server
```
To access the Redis command-line interface (CLI), you can use the redis-cli command:
```
redis-cli
```


