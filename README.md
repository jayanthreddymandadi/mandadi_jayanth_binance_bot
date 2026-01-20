REPOSITORY NAME
================
mandadi_jayanth_binance_bot


README.md
=========

# Binance Futures Order Bot (CLI-Based)

## Author
Mandadi Jayanth Reddy  
GitHub: https://github.com/jayanthreddymandadi  

---

## Project Overview

This project is a CLI-based Binance USDT-M Futures Order Bot developed as part of the Python Developer assignment.

The objective of this assignment is to demonstrate:
- Python fundamentals
- Modular code design
- Order execution logic
- Input validation
- Logging and documentation

⚠️ Note:
This project uses simulated order execution for safety. The architecture is designed such that real Binance API integration can be added with minimal changes.

---

## Features Implemented

### Core Orders (Mandatory)
- Market Orders
- Limit Orders

### Advanced Orders (Bonus)
- OCO (One-Cancels-the-Other)
- TWAP (Time-Weighted Average Price)

### Validation & Logging
- Validation of symbol, side, quantity, and price
- All actions (orders, executions, errors) are logged
- Structured logging using `bot.log`

---

## Project Structure

mandadi_jayanth_binance_bot/
│
├── src/
│   ├── market_orders.py        # Market order logic
│   ├── limit_orders.py         # Limit order logic
│   ├── utils.py                # Logger and helper functions
│   └── advanced/
│       ├── oco.py              # OCO order simulation
│       └── twap.py             # TWAP strategy simulation
│
├── bot.log                     # Execution logs
├── report.pdf                  # Screenshots and explanation
└── README.md                   # Documentation

---

## Requirements

- Python 3.9+
- Standard Python libraries only

(Optional for real API integration)
- python-binance
- python-dotenv

---

## How to Run (CLI Commands)

Open terminal in the project root directory.

### Market Order
python src/market_orders.py BTCUSDT BUY 0.01

### Limit Order
python src/limit_orders.py BTCUSDT SELL 0.01 25000

### OCO Order
python src/advanced/oco.py BTCUSDT SELL 0.01 26000 24000

### TWAP Strategy
python src/advanced/twap.py BTCUSDT BUY 0.05 5

---

## Logging

All executions are logged in the file:

bot.log

Example log entries:

2026-01-20 | INFO | Market order executed: {'symbol': 'BTCUSDT', 'side': 'BUY', 'quantity': 0.01, 'status': 'FILLED'}

2026-01-20 | INFO | Limit order placed: {'symbol': 'BTCUSDT', 'side': 'SELL', 'quantity': 0.01, 'price': 25000, 'status': 'OPEN'}

2026-01-20 | INFO | OCO order simulated: {'symbol': 'BTCUSDT', 'price': 26000, 'stop_price': 24000, 'status': 'PLACED'}

2026-01-20 | INFO | TWAP slice executed: {'slice': 1, 'quantity': 0.01, 'status': 'EXECUTED'}

---

## Design Decisions

- CLI-based execution for simplicity
- Modular architecture for scalability
- Separation of core and advanced strategies
- Simulation used to avoid real fund risk
- Logging implemented for traceability

---

## Future Enhancements

- Real Binance API integration
- Stop-Limit orders
- Grid trading strategy
- Risk management module
- Unit tests and Docker support

---

## Conclusion

This project fulfills all requirements of the Python Developer – Binance Futures Order Bot assignment, including bonus features.

It demonstrates clean Python code, trading logic understanding, logging, validation, and extensibility.

---

END OF README
