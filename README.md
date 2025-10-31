# Quick Setup for testing

Local Gravwell instance for testing ingesters

## Setup

1. Copy `.env.example` to `.env` and add your ingest auth secret:
   ```bash
   cp .env.example .env
   ```

2. Place your license file at `stage/backend/license`

3. Start:
   ```bash
   docker compose up
   ```

## Access

- **Frontend**: http://localhost:8999
- **Backend**: localhost:4023

## Testing

Send test data to your ingester:
```bash
curl -d $'entry1\nentry2\nentry3' http://localhost:4023/your-ingester-path
```
