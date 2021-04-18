Though the guide can be executed by Windows users too, it assumes you are running on a unix environment. 

# Software dependencies
The following software is required to get the application up and running:
- Git
- Docker (v17+)
- Curl, unzip utilities

# Get the S&C code
- Clone the two repositories
```
git clone https://github.com/loreV/SeC
git clone https://github.com/loreV/SeC-Frontend
```

# Service dependencies
In order to execute S&C, you will need the following services running on your system:
- MongoDB (v4+)
- OpenElevation

## Preparing your dependencies using docker environment
The maintained approach is to use the provided `docker-compose` file, included in the `SeC` repository. Alternatively you can run all containers by yourself.
### Method 1: Docker-compose
```
cd SeC/docker
sh rset_download.sh
docker-compose up
```
All dependencies shall be now up and running.
### Method 2: Docker commands
Run the following commands to get the images up and running:
#### Mongo
```
docker run -d --name local_mongo -p 27017:27017 mongo
```
#### OpenElevation
- First, download the SRTM250m dataset in a new data folder:
```
mkdir data && cd data && curl http://www.sentieriecartografia.it/wp-content/uploads/2021/02/srtm_39_04.zip --output srtm_39_04.zip 
```
(Alternatively, if Curl is not available, download SRTM_39_04.zip manually in ./data folder)
Then unzip the package:
```
unzip srtm_39_04.zip
```
- Finally, run the docker container while including the dataset:
```
docker run -t -i -v $(pwd)/data:/code/data -p 8080:8080  openelevation/open-elevation
```
All dependencies shall be now up and running.

# Run
Now that the dependencies are up and running, you are ready to compile and launch the S&C components.

## The service
- As for SeC service, modify the app.properties to fit your system requirements, then follow the README.md file.

## The Frontend
- In order for the frontend to run, the service must be first up and running
- To execute the frontend, follow the README.md file in the SeC-Frontend folder