# zkVerify Validator Node - Docker Compose Setup & Troubleshooting

This repository provides a step-by-step guide to setting up a zkVerify validator node using Docker Compose, along with troubleshooting tips.

## Quick Start

```bash
git clone https://github.com/YOUR-USERNAME/zkverify-validator-guide.git
cd zkverify-validator-guide
./scripts/init.sh
./scripts/start.sh
```

## Requirements
- Ubuntu 22.04 (WSL2 or native)
- Docker
- Docker Compose plugin v2+
- Git

## Troubleshooting
Check logs:
```bash
docker logs -f validator-node
```
If you see errors like `basic-block-import-worker failed` or `SelectNextSome polled after terminated`, check [Troubleshooting.md](./TROUBLESHOOTING.md).
