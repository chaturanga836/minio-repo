sudo chown -R 1000:1000 ./minio/data
sudo chmod -R 775 ./minio/data
docker compose up -d

if docker remap enabled,
then 

sudo chown -R 100000:100000 /home/ubuntu/minio-repo/minio/data

## check if Remap is enabled 

cat /etc/docker/daemon.json