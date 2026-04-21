# Node-RED Project

A Docker-based Node-RED instance for flow automation and IoT applications.

## Quick Start

### Prerequisites
- Docker (v29.4+)

### Running Node-RED

Start the container:
```bash
docker run -d -p 1880:1880 -v node_red_data:/data --name nodered nodered/node-red
```

Access the UI at: `http://localhost:1880`

### Stop/Start Container

Stop:
```bash
docker stop nodered
```

Start:
```bash
docker start nodered
```

## Configuration

Node-RED configuration is stored in the `config/` directory, including:
- `config/flows.json` - Your node flows
- `config/settings.js` - Node-RED settings
- `config/.config.json` - Custom configuration

## Project Structure

```
nodered-project/
├── config/           # Node-RED data and configuration
├── README.md         # This file
└── .git/             # Git repository
```

## Useful Commands

View logs:
```bash
docker logs -f nodered
```

Access container shell:
```bash
docker exec -it nodered bash
```

Remove container (keeps data volume):
```bash
docker stop nodered && docker rm nodered
```

## Links

- [Node-RED Documentation](https://nodered.org/docs/)
- [Node-RED Docker Hub](https://hub.docker.com/r/nodered/node-red)

## Notes

- Configuration is persisted across restarts
- Backup the `config/` directory regularly
- Docker volume `node_red_data` contains all runtime data
