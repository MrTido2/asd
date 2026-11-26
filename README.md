<img width="1580" height="512" alt="image" src="https://github.com/user-attachments/assets/e84b9b5b-c09a-4fe7-a451-f3b8525e21d8" /># 
docker run --rm -v portainer_data:/data -v ${PWD}:/backup alpine tar xzvf /backup/portainer_backup.tar.gz -C /data
docker run -d -p 8000:8000 -p 9000:9000 --name=portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce:latest


//


docker volume create postgres-server-master_data
docker run --rm -v postgres-server-master_data:/data -v ${PWD}:/backup alpine tar xzvf /backup/postgres_backup_tar.gz -C /data

docker volume create pgadmin_data
docker run --rm -v pgadmin_data:/data -v ${PWD}:/backup alpine tar xzvf /backup/pgadmin_backup_tar.gz -C /data


//

docker exec -t postgres-server pg_dumpall -c -U myuser123 > ~/full_db.sql

