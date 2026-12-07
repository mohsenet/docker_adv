### Configure a Registry Mirror (ir)

Create or modify the `/etc/docker/daemon.json` file:
```bash
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json <<-'EOF'
{
  "registry-mirrors": ["https://registry.docker.ir"]
}
EOF
```

Reload the configuration and restart Docker
```bash
sudo systemctl daemon-reload
sudo systemctl restart docker
```

Verify the configuration is in effect
```bash
docker info | grep -A2 "Registry Mirrors"
```

test
```bash
docker run hello-world
```

---

### Multi mirror

Configure alternative mirrors

```bash
sudo mkdir -p /etc/docker
```
```bash
sudo touch /etc/docker/daemon.json
```

```bash
sudo tee /etc/docker/daemon.json <<'EOF'
{
  "registry-mirrors": [
    "https://docker.arvancloud.ir",
    "https://mirror2.chabokan.net",
    "https://docker.iranserver.com",
    "https://registry.docker.ir",
    "https://docker-mirror.liara.ir",
    "https://mirror-docker.runflare.com",
    "https://hub.megan.ir",
    "https://docker.kernel.ir",
    "https://docker.hyperclouds.ir",
    "https://mirrors.pardisco.co"
  ]
}
EOF
```

Validate configuration
```bash
sudo dockerd --validate --config-file=/etc/docker/daemon.json
```

Restart Docker
```bash
sudo systemctl restart docker
```

Verify
```bash
docker info | grep -A10 "Registry Mirrors"
```

Automatically test Iranian mirrors
```python
mirrors=(
  "https://docker.arvancloud.ir"
  "https://mirror2.chabokan.net"
  "https://docker.iranserver.com"
  "https://registry.docker.ir"
  "https://docker-mirror.liara.ir"
  "https://mirror-docker.runflare.com"
  "https://hub.megan.ir"
  "https://docker.kernel.ir"
  "https://docker.hyperclouds.ir"
  "https://mirrors.pardisco.co"
)

for mirror in "${mirrors[@]}"; do
  echo "Testing: $mirror"

  curl -sS -o /dev/null \
    --connect-timeout 5 \
    --max-time 10 \
    -w "HTTP: %{http_code} | Time: %{time_total}s\n" \
    "$mirror/v2/"

  echo "----------------------------------------"
done
```

Directly pull images from a specific mirror
```bash
docker pull docker.arvancloud.ir/qdrant/qdrant:v1.18.2
docker pull docker.iranserver.com/qdrant/qdrant:v1.18.2
docker pull mirror2.chabokan.net/qdrant/qdrant:v1.18.2
```

