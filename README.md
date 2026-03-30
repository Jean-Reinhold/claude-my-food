# claude-my-food

Automate food ordering from Brazilian delivery websites using [Claude Code](https://docs.anthropic.com/en/docs/claude-code) and Chrome MCP browser automation.

No application code — just Claude Code configuration, slash commands, and a `.env` file with your delivery info. Claude drives the browser for you.

## Prerequisites

- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) installed
- Chrome with the [Claude-in-Chrome extension](https://chromewebstore.google.com/detail/claude-in-chrome/eknfhbgabemaopidjfdhonlhciakbfdb) installed and connected
- Python 3 with `python-dotenv`: `pip install python-dotenv`

## Quick Setup

```bash
git clone <this-repo>
cd claude-my-food
cp .env.example .env
# Edit .env with your real name, phone, and address
claude
```

Then inside Claude Code:

```
/order-circulus
```

## Supported Restaurants

| Restaurant | Platform | Command | Menu |
|---|---|---|---|
| Circulus Lanches | Anota AI | `/order-circulus` | Lanches, cachorros, porcoes, bebidas |
| MeuAlmoco | MenuDino | `/order-meualmoco` | Buffet digital, refeicoes, linha saudavel, vegetarianos, sobremesas, bebidas |

## How It Works

```
You run /order-circulus
        |
Claude asks what you want to order
        |
You pick items from the menu
        |
Claude opens Chrome → navigates to the restaurant
        |
Adds items to cart → shows you the cart summary
        |
You confirm → Claude fills address from .env
        |
Selects "credit card on delivery" payment
        |
Shows final total → asks for your OK
        |
You say "yes" → Claude clicks "Finalizar pedido"
```

## Adding a New Restaurant

1. Create `.claude/commands/order-{slug}.md` with the skill prompt
2. Include the restaurant's menu, URL, and platform-specific checkout steps
3. Use `.env` fields for address/payment — no new env vars needed
4. Follow the conventions in `CLAUDE.md`

## Security

- Your personal info (name, phone, address) lives in `.env`, which is gitignored
- No secrets are stored in any committed file
- `.claude/settings.local.json` only contains tool permissions — safe to commit
