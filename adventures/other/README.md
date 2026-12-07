

remote registry

local registry


### Docker Images

Images stored in these path
```bash
cd /var/lib/docker/
```

List all downloaded images
```bash
sudo docker images
```

Where the actual layers live on disk
```bash
sudo ls -la /var/lib/docker/overlay2/
```

Better Way to Access Your Containers/Images
```bash
# All downloaded images
sudo docker images

# All running containers
sudo docker ps

# All volumes (your MySQL/ES/MinIO data lives here)
sudo docker volume ls

# Inspect a specific container (shows mounts, IP, image, etc.)
sudo docker inspect docker-ragflow-cpu-1

# See the actual on-disk path of a volume
sudo docker volume inspect docker_mysql_data
```

Switch to `official Docker CE`
```bash
# Remove snap version
sudo snap remove docker

# Install official Docker Engine
sudo apt update
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu jammy stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

---

### Three volume mount types
```yml
# Named volume (what this file uses) — managed by Docker, portable
volumes: [db:/var/lib/postgresql/data]

# Bind mount — maps a host path directly
volumes: [./pgdata:/var/lib/postgresql/data]

# Anonymous volume — no name, hard to reference/reuse
volumes: [/var/lib/postgresql/data]
```

---

### Find the volume on srv1(your host)

Since your Compose project is named advanced-rag, the default volume name is advanced-rag_embedding_models. To print its host path, run:
```bash
docker volume inspect advanced-rag_embedding_models --format '{{.Mountpoint}}'
```
To verify both mounts on the running container, run this from your project directory:
```bash
docker inspect "$(docker compose ps -q embedding)" \
  --format '{{range .Mounts}}{{println .Type .Source "->" .Destination}}{{end}}'
```

---

### set the output format of the build progress to "plain text mode"

```bash
docker compose --progress plain build qdrant
```

---

Uninstalled Docker that installed with snap
```bash
sudo snap remove --purge docker
```
