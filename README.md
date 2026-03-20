# Trading Bot - Binance Futures Testnet

## Setup

1. Install dependencies:
pip install -r requirements.txt

2. Add your Binance Testnet API keys in cli.py

## Run

### Market Order
python cli.py --symbol BTCUSDT --side BUY --type MARKET --quantity 0.001

### Limit Order
python cli.py --symbol BTCUSDT --side SELL --type LIMIT --quantity 0.001 --price 50000

## Features
- Market & Limit orders
- BUY/SELL support
- CLI input
- Logging to bot.log
- Error handling

## Assumptions
- User provides correct symbol
- Binance Testnet account is active