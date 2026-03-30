# claude-my-food

Food ordering automation via Claude Code skills and Chrome MCP browser automation.

## Prerequisites

- Chrome browser with the [Claude-in-Chrome](https://chromewebstore.google.com/detail/claude-in-chrome/eknfhbgabemaopidjfdhonlhciakbfdb) extension installed and connected
- `python-dotenv` pip package: `pip install python-dotenv`

## Environment Setup

1. Copy `.env.example` to `.env`
2. Fill in your real delivery info (name, phone, address)
3. `.env` is gitignored — your PII is never committed

## Available Commands

- `/order-circulus` — Order from Circulus Lanches (lanches, cachorros, porcoes, bebidas)
- `/order-meualmoco` — Order from MeuAlmoco (buffet digital, refeicoes, linha saudavel, vegetarianos, sobremesas, bebidas)

## Conventions for Adding New Restaurant Skills

- One command file per restaurant: `.claude/commands/order-{slug}.md`
- All skills share the `.env` for address and personal info
- Payment is always **cartao de credito na entrega** (credit card upon delivery) — never online/PIX
- Always ask the user what they want to order before automating
- Always show a cart summary and get explicit confirmation before finalizing
- Take screenshots at key steps for visual verification
- Never confirm an order without explicit user approval — always show totals first

## Safety Rules

- **Never** click "Finalizar pedido" without the user explicitly saying "yes"
- Always display the full order summary (items, delivery fee, total) before asking for confirmation
- If the restaurant is closed or an item is unavailable, inform the user and stop
