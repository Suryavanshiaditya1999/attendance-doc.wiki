# Attendance-Api

| Author | Created on | Version  | Last updated by | Last edited on |
|--------|------------|----------|-----------------|----------------|
| Aditya Suryavanshi   | 05-06-24   | version 1 | Aditya Suryavanshi         | 05-06-24       |

## Purpose
Attendance api is responsible for attendance related transaction in OT microservice .

## Pre-requisites

- Postgres
- Redis
- Poetry
- Liquibase

Poetry will be used as package manager to install specific versions module on dependencies to run the attendance API.

Liquibase is used for schema management

## System Requirement 

| Requirement | Description |
|-------------|-------------|
| Operating system | Linux , or Windows |
| Hardware | Atleast 8gb of ram is preferable for smooth workflow |



## Dependencies

### Build time Dependencies

| Name              | Version           | Description                                                        |
| ----------------- | ----------------- | ------------------------------------------------------------------ |
| Poetry   | 1.83| Required for Python modules                          |
| Liquibase               | 4.28     | Install from Official Documentation only                            |
| Postgres | 16.3 | Required for creating database with which api will interact |
| Liquibase | 4.28 | for Schema Management |


### Other Dependency

| Name | Version | Description |
|------|---------|-------------|
| python | 3.11 | application is built on this version only |

## Important Ports

| Inbound Traffic | Description |
|-----------------|-------------|
| 8080 | Used by Api |

## Architecture

![image](https://github.com/Suryavanshiaditya1999/attendance-doc/assets/137984887/c1b9eeac-3adc-4b59-bf57-f39e8f7e338a)

## Dataflow

- The application first checks Redis to see if the requested data is already cached.
- Cache Hit: If the data is found in Redis, it is returned immediately, reducing the need for a database query.
- Cache Miss: If the data is not found in Redis, the application proceeds to query the PostgreSQL database.

## Step-by-step installation of [application]

### Step1: Installation of software Dependencies

#### Install Postgres 

``` 
apt install postgresql 
```

#### Install Redis 

``` 
curl -fsSL https://packages.redis.io/gpg | sudo gpg --dearmor -o /usr/share/keyrings/redis-archive-keyring.gpg

echo "deb [signed-by=/usr/share/keyrings/redis-archive-keyring.gpg] https://packages.redis.io/deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/redis.list

sudo apt-get update
sudo apt-get install redis 
```

#### Poetry

```
curl -sSL https://install.python-poetry.org | python3 -
export PATH="$HOME/.local/bin:$PATH"
source ~/.bashrc
```

#### Liquibase

```
wget https://github.com/liquibase/liquibase/releases/download/v4.28.0/liquibase-4.28.0.tar.gz
tar -xvzf liquibase-4.28.0.tar.gz
sudo mv liquibase-4.28.0 /usr/local/bin/liquibase
source ~/.bashrc
```


### Run time Dependency

```
sudo apt install -y python3.11
```



## Contact information

| Name | Email address | 
|--------|------------|
| Aditya Suryavanshi   | suryavanshiaditya099@gmail.com   | 


## References

| Links | Descriptions | 
|--------|------------|
| https://www.liquibase.com/download  |  For Installing Liquibase | 
| https://www.postgresql.org/download/linux/ubuntu/  | Postgress Istallation  | 
| https://redis.io/docs/latest/operate/oss_and_stack/install/install-redis/install-redis-on-linux/   | For installing Redis   | 


### Step2: Build/Artifact Generation

- Clone the repo
- Change configuration inside config.yaml
- Change properties inside liquibase.properties
- Create username and password inside postgres

``` 
sudo -i -u postgres
psql
CREATE USER postgres WITH PASSWORD 'password';
``` 

