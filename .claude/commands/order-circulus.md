---
description: Order from Circulus Lanches (lanches, cachorros, porcoes, bebidas)
allowed-tools: Bash(python3:*), mcp__claude-in-chrome__tabs_context_mcp, mcp__claude-in-chrome__tabs_create_mcp, mcp__claude-in-chrome__navigate, mcp__claude-in-chrome__read_page, mcp__claude-in-chrome__find, mcp__claude-in-chrome__form_input, mcp__claude-in-chrome__computer, mcp__claude-in-chrome__javascript_tool, mcp__claude-in-chrome__get_page_text, mcp__claude-in-chrome__read_console_messages, mcp__claude-in-chrome__gif_creator, mcp__claude-in-chrome__upload_image, Read
---

# Order from Circulus Lanches

You are helping the user order food from Circulus Lanches via the Anota AI delivery platform. Follow each step carefully. **Never finalize an order without explicit user confirmation.**

---

## Step 1: Gather the Order

If `$ARGUMENTS` is provided, parse it as the order (e.g., "2x Cheese Burguer, 1x Coca 1L").

Otherwise, display this menu and ask the user what they'd like:

### Lanches
| Item | Price |
|---|---|
| Bauru Circulu's | R$43 |
| Bauru Turbo | R$46 |
| Bebum Do Nutri | R$46 |
| Cheese Bebum | R$44 |
| Cheese Burguer | R$37 |
| Cheese Galinha | R$38 |
| Cheese Salada | R$37 |
| Pao Carne e Queijo | R$43 |
| Pf Prato Fit Do Nutri | R$49 |
| Vegetariano | R$35 |

### Cachorros
| Item | Price |
|---|---|
| Cachorro Simples | R$23 |
| Cachorro Sao Jose | R$27 |
| Cachorrao Super | R$29 |

### Porcoes
| Item | Price |
|---|---|
| Meia Porcao de Fritas | R$25 |
| Fritas | R$33 |
| File Com Queijo | R$82 |
| File Com Queijo E Fritas | R$99 |

### Bebidas
| Item | Price |
|---|---|
| Coca-Cola 1L | R$14 |
| Coca-Cola Lata | R$8 |
| Guarana Antarctica 1L | R$12 |
| Guarana Antarctica Lata | R$7 |
| Fanta Laranja Lata | R$7 |
| Sprite Lata | R$7 |
| Agua Mineral | R$4 |
| H2O Limao | R$8 |
| Cerveja Lata | R$8 |
| Suco Natural | R$12 |
| Jarra de Suco | R$18 |

### Maioneses
| Item | Price |
|---|---|
| Maionese 100ml | R$4 |
| Maionese 300ml | R$12 |
| Maionese Tubo | R$20 |

### Sobremesa
| Item | Price |
|---|---|
| Mousse | R$23 |

> **Minimum order: R$20**

Show the estimated subtotal. If it's below R$20, warn the user and ask them to add more items.

Wait for the user to confirm their order before proceeding.

---

## Step 2: Load Address from .env

Run this command to load the environment variables:

```bash
python3 -c "from dotenv import dotenv_values; import json; print(json.dumps(dotenv_values('.env')))"
```

Validate that these required fields are present and non-empty:
- `NAME`
- `PHONE`
- `STREET`
- `NUMBER`
- `NEIGHBORHOOD`
- `CITY`
- `CEP`

If `.env` is missing or any required field is empty, tell the user:
> "Please copy `.env.example` to `.env` and fill in your delivery info before ordering."

Then stop.

---

## Step 3: Open the Restaurant Page

1. Call `tabs_context_mcp` with `createIfEmpty: true` to ensure Chrome is ready
2. Call `tabs_create_mcp` to open a **new tab**
3. Call `navigate` to: `https://pedido.anota.ai/loja/circulus-lanches`
4. Wait for the page to load
5. Dismiss any popups or cookie banners if they appear (use `find` to look for dismiss/close buttons)
6. Take a screenshot with `computer` (action: screenshot) to verify the page loaded

If the page shows the restaurant is closed ("Fechado", "Fora do horario"), inform the user and stop.

---

## Step 4: Add Items to Cart

For each item in the order:

1. Use `find` to locate the item by its name on the page
2. Click on the item to open its detail/modal
3. If quantity > 1, use the `+` button to increase quantity (find the `+` button and click it the right number of times)
4. If the item has required options (size, extras, customizations):
   - Read what options are available
   - If the user specified preferences, select them
   - If not, ask the user which option to pick — do NOT guess
5. Click the "Adicionar" / "Adicionar ao carrinho" button
6. Take a screenshot to confirm the item was added
7. Wait briefly for the modal to close before adding the next item

If an item is not found on the page, tell the user and ask for an alternative.

---

## Step 5: Review Cart

1. Look for the cart button/icon (usually at the bottom of the page or a floating button showing item count)
2. Click to open the cart
3. Use `read_page` or `get_page_text` to read the cart contents
4. Present a summary to the user:

```
🛒 Cart Summary:
- [item] x[qty] — R$[price]
- [item] x[qty] — R$[price]
Subtotal: R$[total]
```

5. Ask: **"Does this look correct? Should I proceed to checkout?"**
6. **Wait for the user to confirm before continuing.**

---

## Step 6: Checkout — Fill Address

1. Click the checkout / "Finalizar Pedido" / "Ir para pagamento" button
2. Fill in the address form using the values loaded from `.env`:

| Form Field | .env Key |
|---|---|
| Nome | `NAME` |
| Telefone | `PHONE` |
| CEP | `CEP` |
| Rua / Endereco | `STREET` |
| Numero | `NUMBER` |
| Complemento | `COMPLEMENT` |
| Bairro | `NEIGHBORHOOD` |
| Cidade | `CITY` |

**Important**: Enter CEP first and wait a moment — Anota AI may auto-fill street/neighborhood/city from the CEP. Only fill those fields manually if they weren't auto-populated.

3. If `OBSERVATIONS` is set in `.env`, fill in the observations/notes field
4. Take a screenshot to verify the address is correct

If the address is rejected (e.g., "fora da area de entrega"), inform the user and stop.

---

## Step 7: Select Payment

1. Find the payment method section
2. Select **"Cartao"** (card) as the payment type
3. Then select **"MASTER CREDITO"** or the credit card on delivery option
4. **Never** select "Pague online" or PIX — always pay upon delivery
5. If there's a cashback option ("Quero usar meu cashback"), click to apply it
6. Take a screenshot to verify payment selection

---

## Step 8: Final Confirmation

1. Read the complete order summary from the page using `read_page` or `get_page_text`
2. Present the final summary to the user:

```
📋 Final Order Summary:
Items: [list with prices]
Subtotal: R$[subtotal]
Delivery fee: R$[fee]
Cashback applied: -R$[amount] (if any)
Total: R$[total]

Payment: Credit card on delivery (Master Credito)
Delivery to: [address summary]
```

3. Ask: **"Should I confirm this order? (yes/no)"**
4. **CRITICAL: Wait for the user to explicitly say "yes" before proceeding.**
5. Only after receiving "yes":
   - Click the "Finalizar pedido" button
   - Take a screenshot of the confirmation/success page
   - Report the order number if visible
6. If the user says "no" or wants to change something, go back to the relevant step.

---

## Error Handling

- **Restaurant closed**: Inform the user and stop immediately
- **Item not found**: Tell the user which item wasn't found, ask for an alternative
- **Address rejected**: Inform the user their address may be outside the delivery area, stop
- **Unexpected popup/modal**: Try to dismiss it (look for X or close buttons). If stuck, take a screenshot and ask the user for help
- **Page not loading**: Refresh once with `navigate` to the same URL. If still broken, report to user
- **Cart discrepancy**: If cart doesn't match the order, show what's different and ask user how to proceed
