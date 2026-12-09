# Bitunix Futures MCP

A standalone MCP server for Bitunix USDT-M futures. No LLM, no Telegram, no database: any MCP agent
(Claude, Cursor, your own agent) connects with **its own Bitunix API key + secret** and gets every REST endpoint,
smart trading tools and live WebSocket data.

## Run

```bash
pip install -r requirements.txt
python -m bitunix_mcp            # listens on $PORT (default 8080), endpoint /mcp
```

Docker / Railway: deploy this repo (Dockerfile included), then Generate Domain. Endpoint: `https://<domain>/mcp`.

## Connect an agent

Transport: Streamable HTTP. Credentials, any one of:

| How | Value |
| --- | --- |
| Headers | `X-Bitunix-Api-Key: <key>` and `X-Bitunix-Secret-Key: <secret>` |
| Header | `Authorization: Bearer <key>:<secret>` |
| URL (clients without headers) | `https://<domain>/mcp/<key>/<secret>` (keep it secret) |

Example `.mcp.json`:

```json
{"mcpServers": {"bitunix": {"type": "http", "url": "https://<domain>/mcp",
  "headers": {"X-Bitunix-Api-Key": "...", "X-Bitunix-Secret-Key": "..."}}}}
```

The keys are checked against Bitunix once. Each key pair gets its own session (REST client, public + private
WebSocket, trading engine); idle sessions close after `MCP_SESSION_IDLE_S`.

## Tools (67)

- **REST**: every official endpoint as `api_*` (place/modify/cancel orders, TP/SL, positions, leverage, margin mode,
  kline, depth, tickers, funding, history...).
- **Trading**: open_position, close_position, close_all_positions, reverse_position, ladder_orders, set_tpsl,
  set_tp_ladder, move_stop_to_breakeven, calc_position_size, estimate_liquidation, account_overview, risk_status,
  update_risk_settings, set_dry_run, performance_report, trade_journal.
- **Analysis**: market_snapshot, technical_analysis, multi_timeframe_analysis, scan_market, funding_scan.
- **WebSocket**: live_subscribe (ticker, tickers, price, trade, depth, kline), live_snapshot, live_account_state,
  ws_events (private pushes: orders, positions, TP/SL, balance; poll with `since=last_seq`), ws_unsubscribe,
  ws_subscriptions, ws_status.

Orders execute directly (no confirmation step); RISK_* limits still apply.

## Env

See `.env.example`: `PORT`, `MCP_DRY_RUN`, `MCP_ALLOWED_API_KEYS`, `MCP_SESSION_IDLE_S`, `RISK_*`.

## Tests

```bash
pip install pytest pytest-asyncio -r requirements.txt && python -m pytest -q
```
