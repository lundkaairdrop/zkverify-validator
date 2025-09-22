# Troubleshooting zkVerify Validator Node

## Common Issues

### 1. Docker Compose not found
Error:
```
verify_required_commands Error: 'docker compose' is required
```
Fix:
```bash
sudo apt update
sudo apt install docker-compose-plugin -y
docker compose version
```

### 2. Node crashes with `basic-block-import-worker failed`
This is a known bug. Steps:
- Ensure you're on the latest image
- Restart the container:
```bash
docker compose restart validator-node
```
- If it persists, [open an issue](https://github.com/zkVerify/zkVerify/issues) with logs.

### 3. Collecting Logs
```bash
docker logs -f validator-node > validator-node.log 2>&1
```

Attach `validator-node.log` when reporting issues.
