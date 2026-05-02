# Echo Crypto Trading Bot

Automated cryptocurrency trading platform that executes high-frequency buy-low-sell-high strategies.

## Features

- Real-time market data via WebSocket feeds
- Multiple trading strategies (RSI, MACD, Bollinger Bands, MA Crossover)
- Risk management with stop-loss and take-profit
- Paper trading mode for safe testing
- Admin dashboard with real-time analytics
- Multi-exchange support via CCXT library

## Tech Stack

- **Backend**: FastAPI (Python 3.11+)
- **Frontend**: React + TypeScript + TailwindCSS
- **Database**: PostgreSQL + Redis
- **Trading Engine**: CCXT exchange library

## Quick Start

1. Clone this repository
2. Copy `.env.example` to `.env` and configure your settings
3. Run `docker-compose up -d`
4. Access the dashboard at `http://localhost:3000`
5. Access the API at `http://localhost:8000`

## Project Structure

```
/backend        - FastAPI server, trading engine, WebSocket handlers
/frontend       - React dashboard with real-time charts
/nginx          - Reverse proxy configuration
/docker         - Docker build files
```

## Disclaimer

This software is for educational purposes only. Cryptocurrency trading involves significant financial risk. Use at your own risk.
