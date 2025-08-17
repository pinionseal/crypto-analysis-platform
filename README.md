# Crypto Analysis Platform - SMIS

Bitcoin market intelligence system with real-time analysis.

## Live Production
Currently running on Vultr VPS

## Features
- Real-time Bitcoin price tracking
- Market analysis dashboard
- Data export for ChatGPT analysis
- 24hr volume tracking (needs fix)

## Files
- `index.html` / `bitcoin.html` - Main dashboard 
- `bitcoin-simple.html` - Simplified version
- `btcdata.json` - Market data feed

## Known Issues
- 24hr volume not populating correctly
- Need to add visual charts and trendlines

## Deployment
Static files served via Nginx from `/var/www/html/`
