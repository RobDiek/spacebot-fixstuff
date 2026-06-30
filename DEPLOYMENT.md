# Spacebot Deployment Guide

This guide covers deploying the `nucocloud/spacebot` (latest version from GitHub) using Docker Compose.

## Prerequisites

- Docker and Docker Compose installed
- API keys configured (Anthropic, OpenAI, or OpenRouter)
- For Telegram/Discord bots: Bot tokens and chat IDs

## Preparation

### 1. Backup Current Data

Before upgrading from v0.5.0 to the latest version, backup the data volume:

```bash
# Backup the current spacebot data
docker run --rm -v spacebot_data_old:/data -v $(pwd):/backup \
  alpine tar czf /backup/spacebot_data_backup_$(date +%Y%m%d_%H%M%S).tar.gz -C /data .
```

### 2. Stop Current Instance

```bash
# Check current container name
docker ps | grep spacebot

# Stop the running container
docker stop spacebot_server_1

# Optionally remove it
docker rm spacebot_server_1
```

### 3. Environment Configuration

Create a `.env` file from the template:

```bash
cp .env.example .env
```

Then edit `.env` and add your API keys:

```bash
# Edit with your preferred editor
nano .env
# or
vim .env
```

Required variables:
- At least one of: `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, or `OPENROUTER_API_KEY`

Optional variables for bots:
- `DISCORD_BOT_TOKEN`, `DISCORD_GUILD_ID`, `DISCORD_CHANNEL_IDS`
- `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`

## Deployment

### Option A: Build from Source (Recommended)

Building locally ensures the latest code is used:

```bash
# Build the Docker image
docker-compose build

# Start the service
docker-compose up -d

# Check status
docker-compose logs -f spacebot
```

### Option B: Pull Pre-built Image

If a pre-built image is available:

```bash
# Update image name in docker-compose.yml to pull from ghcr.io
docker-compose up -d
```

## Verification

After deployment, verify the service is running:

```bash
# Check container status
docker ps | grep spacebot

# Check health
docker exec spacebot_server_1 curl http://localhost:19898/api/health

# View logs
docker-compose logs spacebot

# Access web UI
# http://localhost:19898
```

## Data Migration

The new version should be compatible with the data format from v0.5.0. However, to be safe:

1. The first startup will create the necessary database tables and directories
2. Any existing config files in `/data` will be preserved
3. If you backed up the old data, you can restore it by copying files into the volume

## Troubleshooting

### Build Fails

If the Docker build fails:

```bash
# Clean up and retry
docker-compose down --remove-orphans
docker system prune -a
docker-compose build --no-cache
```

### Health Check Fails

```bash
# Check logs
docker-compose logs spacebot | tail -50

# Verify ports are exposed
docker port spacebot_server_1
```

### Database Issues

If you encounter database errors:

```bash
# The database is stored in the volume. To reset:
# WARNING: This will delete all data!
docker-compose down -v
docker-compose up -d
```

## Rollback

To rollback to the previous version (v0.5.0):

```bash
# Stop current instance
docker-compose down

# Restore the old image
docker pull ghcr.io/spacedriveapp/spacebot:v0.5.0

# Update docker-compose.yml to use v0.5.0
# Then:
docker-compose up -d
```

Or use the backup data volume created earlier.

## Production Considerations

For production deployments:

1. Use persistent volumes with proper backups
2. Set resource limits in docker-compose.yml
3. Configure proper logging and monitoring
4. Use a reverse proxy (nginx) for TLS/SSL
5. Implement automated backups of `/data` volume
6. Monitor API keys and rotate them regularly

## Support

For issues or questions:
- Check [Spacebot GitHub](https://github.com/nucocloud/spacebot)
- Review [AGENTS.md](./AGENTS.md) for architecture details
- Check logs: `docker-compose logs spacebot`
