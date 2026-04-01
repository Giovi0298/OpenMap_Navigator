# TileServer and OSRM installation

This file describes how to install TileServer and OSRM using Docker.

The base map is the Italian map, with the option to use the European map as well.

To check the availability of other maps and download the one you need, visit the [Geofabrik website](https://www.geofabrik.de/)

## Architettura
Below is an overview of the project structure:

[ MBTiles ]
        ↓
[ TileServer GL (Docker) ]
        ↓
[ OSRM (Docker) ]
        ↓
[ Browser / Android / iOS ]

## Hardware Requirements
To ensure these two services run properly, we recommend that the machine assigned to the project have at least:
- 4 cores
- 8 GB of RAM (Italy) / 16 GB of RAM (Europe)
- 48 GB of free disk space (this space will not be permanently occupied, but will be needed during the map processing phases)

## TileServer
This chapter outlines the steps for creating and downloading maps and starting the TailServer service.

After choosing where to execute the services container, follow these steps:
1. mkdir tileserver
2. cd tileserver
3. Copy the docker-compose file, which is included with this file, into that folder

### Map
4. mkdir data
5. cd data

### Italy
6. wget https://download.geofabrik.de/europe/italy-latest.osm.pbf
7. docker run --rm -v $(pwd):/data ghcr.io/onthegomap/planetiler --input /data/italy-latest.osm.pbf --output data/italy.mbtiles --area=italy --download

### Europe
6. wget https://download.geofabrik.de/europe-latest.osm.pbf
7. docker run --rm -v $(pwd):/data ghcr.io/onthegomap/planetiler --input /data/europe-latest.osm.pbf --output /data/europe.mbtiles --download

### Start container
8. cd ..
9. docker compose up -d

## OSRM
This chapter outlines the steps for preparing the maps to be used with OSRM and starting the service.

Remaining in the tileserver/data folder, follow these steps:
1. docker run -t -v $(pwd):/data osrm/osrm-backend osrm-extract -p /opt/car.lua /data/italy-latest.osm.pbf
2. docker run -t -v $(pwd):/data osrm/osrm-backend osrm-partition /data/italy-latest.osrm
3. docker run -t -v $(pwd):/data osrm/osrm-backend osrm-customize /data/italy-latest.osrm
4. docker run -d -p 5000:5000 -v $(pwd):/data osrm/osrm-backend osrm-routed --algorithm mld /data/italy-latest.osrm
