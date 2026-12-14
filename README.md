# Service Agent Dashboard

A lightweight Docker container monitoring dashboard designed for resource-constrained edge IoT devices. This application provides a real-time web interface to monitor all running Docker containers on a machine with minimal resource overhead.

## Features

- 🚀 **Lightweight**: Built with Alpine Linux base image (~50MB total)
- 📊 **Real-time Monitoring**: Auto-refreshes every 5 seconds
- 💻 **Resource Efficient**: Optimized for edge IoT devices with limited CPU/memory
- 🐳 **Container Stats**: CPU usage, memory usage, status, ports, and more
- 📱 **Responsive Design**: Works on desktop and mobile devices
- 🔒 **Secure**: Runs as non-root user, read-only Docker socket access

## Quick Start

### Using Docker Compose (Recommended)

```bash
# Clone or navigate to the project directory
cd service-agent-dashboard

# Build and start the dashboard
docker-compose up -d

# View logs
docker-compose logs -f

# Stop the dashboard
docker-compose down
```

The dashboard will be available at: http://localhost:5000

### Using Docker CLI

```bash
# Build the image
docker build -t service-agent-dashboard .

# Run the container (with proper Docker socket permissions)
docker run -d \
  --name service-agent-dashboard \
  -p 5000:5000 \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  --user root \
  --restart unless-stopped \
  service-agent-dashboard

# Alternative: Run with docker group permissions (more secure)
# docker run -d \
#   --name service-agent-dashboard \
#   -p 5000:5000 \
#   -v /var/run/docker.sock:/var/run/docker.sock:ro \
#   --group-add $(getent group docker | cut -d: -f3) \
#   --user 1000:$(getent group docker | cut -d: -f3) \
#   --restart unless-stopped \
#   service-agent-dashboard
```

### Using Pre-built Image

```bash
# If you've pushed to a registry
docker run -d \
  --name service-agent-dashboard \
  -p 5000:5000 \
  -v /var/run/docker.sock:/var/run/docker.sock:ro \
  --restart unless-stopped \
  your-registry/service-agent-dashboard:latest
```

## Resource Requirements

### Minimum Requirements (IoT Edge Devices)
- **CPU**: 0.1 cores (10% of one CPU)
- **Memory**: 64 MB
- **Disk**: ~50 MB for Docker image

### Recommended for Production
- **CPU**: 0.5 cores (50% of one CPU)
- **Memory**: 128 MB
- **Disk**: ~50 MB for Docker image

The docker-compose.yml includes resource limits suitable for constrained environments.

## Configuration

### Port Configuration
Change the port mapping in `docker-compose.yml`:
```yaml
ports:
  - "8080:5000"  # Change 8080 to your desired port
```

### Resource Limits
Adjust resource limits in `docker-compose.yml`:
```yaml
deploy:
  resources:
    limits:
      cpus: '0.5'      # Maximum CPU usage
      memory: 128M     # Maximum memory
    reservations:
      cpus: '0.1'      # Minimum CPU reservation
      memory: 64M      # Minimum memory reservation
```

## API Endpoints

The dashboard exposes the following REST API endpoints:

- `GET /` - Web dashboard interface
- `GET /api/containers` - List all containers with details and stats
- `GET /api/system` - Docker system information

### Example API Usage

```bash
# Get all containers
curl http://localhost:5000/api/containers

# Get system info
curl http://localhost:5000/api/system
```

## Dashboard Features

### System Overview
- Total containers count
- Running/stopped containers
- Total images
- CPU and memory information

### Container Details
- Container ID and name
- Image name and tag
- Current status (running, stopped, paused)
- Port mappings
- Creation timestamp
- Real-time CPU usage percentage
- Real-time memory usage and limits

### Visual Indicators
- Color-coded status badges
- Progress bars for CPU and memory usage
- High usage warnings (>80% turns red)

## Security Considerations

1. **Read-only Docker Socket**: The Docker socket is mounted as read-only (`:ro`)
2. **Non-root User**: Container runs as non-root user (UID 1000)
3. **Minimal Attack Surface**: Alpine Linux base with minimal packages
4. **No External Dependencies**: All assets served from the container

## Troubleshooting

### Dashboard not accessible
```bash
# Check if container is running
docker ps | grep service-agent-dashboard

# Check logs
docker logs service-agent-dashboard

# Verify port is not in use
netstat -an | grep 5000
```

### Cannot connect to Docker daemon
Ensure the Docker socket is properly mounted:
```bash
# Check socket permissions
ls -la /var/run/docker.sock

# Verify socket is accessible in container
docker exec service-agent-dashboard ls -la /var/run/docker.sock
```

### High resource usage
If the dashboard uses too many resources:
1. Increase refresh interval in `templates/index.html` (change `5000` to `10000` for 10 seconds)
2. Reduce resource limits in `docker-compose.yml`
3. Disable stats collection by modifying the API endpoint

## Development

### Local Development
```bash
# Install dependencies
pip install -r requirements.txt

# Run locally (requires Docker daemon)
python app.py

# Access at http://localhost:5000
```

### Building for Different Architectures
```bash
# For ARM devices (Raspberry Pi, etc.)
docker buildx build --platform linux/arm64 -t service-agent-dashboard:arm64 .

# For AMD64
docker buildx build --platform linux/amd64 -t service-agent-dashboard:amd64 .

# Multi-arch build
docker buildx build --platform linux/amd64,linux/arm64 -t service-agent-dashboard:latest .
```

## Project Structure

```
service-agent-dashboard/
├── app.py                 # Flask application
├── requirements.txt       # Python dependencies
├── Dockerfile            # Multi-stage Docker build
├── docker-compose.yml    # Docker Compose configuration
├── README.md            # This file
└── templates/
    └── index.html       # Web dashboard UI
```

## Technology Stack

- **Backend**: Python 3.11 + Flask (minimal web framework)
- **Docker API**: docker-py library
- **Frontend**: Vanilla JavaScript (no frameworks)
- **Base Image**: Alpine Linux 3.x (minimal footprint)

## FAQ

### Does this work with Podman, runc, CRI-O, etc.?

The dashboard talks to a container engine only through the **Docker Engine API**, via the `docker` Python library (see `requirements.txt`) and the client created in `get_docker_client()` in `app.py`. It connects to the socket named by the `DOCKER_HOST` environment variable, defaulting to `unix:///var/run/docker.sock`, and `docker-compose.yml` mounts the host's socket at that path. Whether a runtime works therefore depends entirely on whether it exposes a Docker-compatible API socket:

* **Docker** — yes, this is the documented configuration.
* **Podman** — Podman can expose a Docker-compatible API (`podman system service`, typically at `/run/podman/podman.sock`). Mount that socket into the container (at any path) and set `DOCKER_HOST` to it, e.g. `-v /run/podman/podman.sock:/run/podman/podman.sock:ro -e DOCKER_HOST=unix:///run/podman/podman.sock`; mounting it over `/var/run/docker.sock` in the container works too. Some Docker-specific stats fields may be absent or zero through Podman's compatibility API — the per-container stats code already tolerates missing/zero values. (Not tested against Podman for this change; the `DOCKER_HOST` handling previously overwrote any caller-provided value, which this change fixes.)
* **runc** — no, not directly. runc is the low-level OCI runtime that Docker/Podman/CRI-O drive underneath; it exposes no API socket of its own for `docker-py` to talk to.
* **CRI-O** — no, not as-is. CRI-O exposes the CRI (gRPC) API, not the Docker API, so a CRI client (or an exporter such as cAdvisor) would be needed instead of the `docker` library.
* **Other runtimes** — the same rule applies: works only if the runtime provides a Docker-compatible API socket that can be mounted into the dashboard container.

### Can it be deployed with Open Horizon and aggregated into a single dashboard up north?

Not as shipped today — two separate gaps:

1. **No Open Horizon service definition exists in this repo.** The Makefile's `publish-*`/`agent-run` targets reference `service.json`, `service.policy.json`, `deployment.policy.json`, `node.policy.json` and `pattern.json`, but none of those files are present, so `make publish` cannot currently work. Deploying via Open Horizon would require adding those definitions, including a deployment `binds` entry that mounts the node's engine socket into the container (e.g. `/var/run/docker.sock:/var/run/docker.sock:ro`).
2. **No north-side aggregation exists.** Each instance is strictly local: it reads its own node's socket and its web UI polls its own relative `/api/system` and `/api/containers` endpoints (see `templates/index.html`). There is no configuration in `app.py` for an upstream/north endpoint, and "Multi-host support" is still listed under *Future Enhancements* below.

What is already usable for aggregation: `/api/containers` and `/api/system` are plain JSON GET endpoints, so once the dashboard is deployed per-node (via Open Horizon or otherwise) a north-side aggregator could poll each node's dashboard and merge the results into a single view. That aggregator component does not exist in this repo yet.

## License

This project is provided as-is for monitoring Docker containers on edge devices.

## Contributing

Feel free to submit issues and enhancement requests!

## Support

For issues or questions:
1. Check the troubleshooting section
2. Review Docker logs: `docker logs service-agent-dashboard`
3. Verify Docker socket permissions
4. Ensure Docker daemon is running

## Performance Tips

1. **Reduce Refresh Rate**: Modify the JavaScript interval in `index.html`
2. **Limit Container Stats**: Only collect stats for running containers
3. **Use Resource Limits**: Always set CPU and memory limits in production
4. **Monitor Dashboard**: Use the dashboard to monitor itself!

## Future Enhancements

Potential improvements for future versions:
- Container start/stop/restart controls
- Log viewing capability
- Historical metrics and graphs
- Alert notifications
- Multi-host support
- Authentication/authorization