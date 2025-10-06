# Storage - MinIO

Minimal MinIO installation in Docker with the admin console.

## Requirements
- Docker and Docker Compose
- Docker network `vehis2-lan` (external). If it doesn't exist, create it:
  ```bash
  docker network create vehis2-lan
  ```

## Run
```bash
docker compose up -d
```

## Access
- Web Console: http://localhost:9090
- S3 API: http://localhost:9000
- Credentials (set in docker-compose):
  - MINIO_ROOT_USER: `minioadmin`
  - MINIO_ROOT_PASSWORD: `minioadminpassword`

## Persistent data
Data is stored in the Docker volume `minio_data` mounted to `/data` in the container.

## Create a bucket
- Via console: Log in to http://localhost:9090 and create a new bucket.
- (Optional) Via `mc`:
  ```bash
  docker run --rm --network=vehis2-lan minio/mc \
    alias set local http://minio:9000 minioadmin minioadminpassword && \
    mc mb local/vehis-bucket
  ```
