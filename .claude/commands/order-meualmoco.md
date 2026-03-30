---
description: Order from MeuAlmoco (buffet digital, refeicoes, linha saudavel, vegetarianos, sobremesas, bebidas)
allowed-tools: Bash(python3:*), mcp__claude-in-chrome__tabs_context_mcp, mcp__claude-in-chrome__tabs_create_mcp, mcp__claude-in-chrome__navigate, mcp__claude-in-chrome__read_page, mcp__claude-in-chrome__find, mcp__claude-in-chrome__form_input, mcp__claude-in-chrome__computer, mcp__claude-in-chrome__javascript_tool, mcp__claude-in-chrome__get_page_text, mcp__claude-in-chrome__read_console_messages, mcp__claude-in-chrome__gif_creator, mcp__claude-in-chrome__upload_image, Read
---

# Order from MeuAlmoco

You are helping the user order food from MeuAlmoco via the MenuDino delivery platform. Follow each step carefully. **Never finalize an order without explicit user confirmation.**

---

## Step 1: Gather the Order

If `$ARGUMENTS` is provided, parse it as the order (e.g., "1x Buffet Digital, 1x Coca-Cola 350ml").

Otherwise, display this menu and ask the user what they'd like:

### Buffet Digital (R$ 32,90)
> Options change daily — the skill will read today's choices from the page when adding to cart.
> Includes selections for: Salada, Carb/Grão, Proteína, Complemento 1, Complemento 2, Talheres.

### Especiais do dia
> Items rotate daily. Current reference examples below — actual availability will be confirmed on the page.

| Item | Price |
|---|---|
| Varies daily | ~R$ 24,90–27,90 |

### Refeicoes
| Item | Price |
|---|---|
| Prato feito (PF) | R$ 26,90 |
| Filé de frango grelhado com arroz e salada | R$ 27,90 |
| Bife acebolado com arroz e salada | R$ 27,90 |
| Filé de peixe grelhado com arroz e salada | R$ 27,90 |

### Linha Saudavel
| Item | Price |
|---|---|
| Salada Caesar com frango | R$ 27,90 |
| Bowl proteico | R$ 32,90 |
| Wrap integral de frango | R$ 25,90 |
| Salada tropical | R$ 23,90 |
| Bowl vegano | R$ 28,90 |
| Salada caprese com frango | R$ 27,90 |
| Wrap integral vegano | R$ 25,90 |

### Vegetarianos
| Item | Price |
|---|---|
| PF vegetariano | R$ 24,90 |
| Lasanha de berinjela | R$ 25,90 |
| Escondidinho de legumes | R$ 24,90 |

### Sobremesas
| Item | Price |
|---|---|
| Brigadeiro | R$ 2,50 |
| Beijinho | R$ 2,50 |
| Pudim | R$ 8,00 |
| Mousse de maracuja | R$ 7,00 |
| Mousse de chocolate | R$ 7,00 |
| Fatia de bolo | R$ 6,00 |
| Salada de frutas | R$ 8,00 |
| Gelatina | R$ 4,00 |
| Cocada | R$ 3,00 |
| Doce de leite | R$ 5,00 |

### Bebidas
| Item | Price |
|---|---|
| Coca-Cola 350ml | R$ 5,00 |
| Coca-Cola 600ml | R$ 7,00 |
| Coca-Cola Zero 350ml | R$ 5,00 |
| Guarana Antarctica 350ml | R$ 4,50 |
| Guarana Antarctica 600ml | R$ 6,00 |
| Fanta Laranja 350ml | R$ 4,50 |
| Fanta Uva 350ml | R$ 4,50 |
| Sprite 350ml | R$ 4,50 |
| Agua mineral 500ml | R$ 3,00 |
| Agua mineral com gas 500ml | R$ 3,50 |
| Suco natural laranja | R$ 6,00 |
| Suco natural abacaxi | R$ 6,00 |
| Suco natural maracuja | R$ 6,00 |
| Suco natural morango | R$ 7,00 |
| Cha gelado limao | R$ 5,00 |
| Cha gelado pessego | R$ 5,00 |
| Limonada | R$ 5,00 |
| Suco de acai 300ml | R$ 7,00 |

> **Horario de funcionamento:** SEG-SEX 09:30–14:00, SAB 10:30–14:00, Domingo fechado.
> No minimum order requirement.

Show the estimated subtotal. Wait for the user to confirm their order before proceeding.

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
3. Call `navigate` to: `https://meualmoco.menudino.com/`
4. Wait for the page to load
5. Dismiss any popups or cookie banners if they appear (use `find` to look for dismiss/close buttons)
6. Check if the page shows "Fechado" or closed status — if so, inform the user of operating hours (SEG-SEX 09:30–14:00, SAB 10:30–14:00) and stop
7. Take a screenshot with `computer` (action: screenshot) to verify the page loaded

---

## Step 4: Add Items to Cart

### Regular items (Refeicoes, Linha Saudavel, Vegetarianos, Sobremesas, Bebidas, Especiais do dia)

For each item in the order:

1. Use `find` to locate the item by its name on the page
2. Click on the item to open its product modal (URL will change to `?produto=NAME&item=UUID`)
3. If quantity > 1, use the `+` button to increase quantity
4. If the item has any required options, read them from the modal and either:
   - Select user-specified preferences, or
   - Ask the user which option to pick — do NOT guess
5. Click the red "ADICIONAR" button to add to cart
6. Take a screenshot to confirm the item was added
7. Wait for the modal to close before adding the next item

### Buffet Digital items (complex multi-step flow)

The Buffet Digital has option groups that **change daily**. You MUST read options dynamically from the page.

1. Use `find` to locate the Buffet Digital item and click to open its modal
2. Use `read_page` or `get_page_text` to read **all option groups** displayed in the modal
3. Present each option group to the user with the available choices:
   - **Salada** (Obrigatório, typically 1-2 choices, checkboxes)
   - **Carb/Grão** (typically 1 choice, radio buttons)
   - **Proteína** (Optional, checkboxes)
   - **Complemento 1** (Obrigatório, radio buttons)
   - **Complemento 2** (radio buttons, may include "Nenhum")
   - **Talheres plásticos** (Optional, +R$ 1,00)
4. Ask the user for their selections for each group
5. Select options by using `find` to locate each option and `computer` to click checkboxes/radio buttons
6. Fill the observations field if the user has any notes
7. Click the red "ADICIONAR" button
8. Take a screenshot to confirm the item was added
9. Wait for the modal to close

**CRITICAL:** Do NOT hardcode option names — always read them from the page. If a user-requested option is not available today, inform them and show the alternatives that are available.

If an item is not found on the page, tell the user and ask for an alternative.

---

## Step 5: Review Cart

1. Find the floating cart button (usually at the bottom of the page showing item count and total)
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

1. Click the checkout / proceed button to go to the delivery/address form
2. Select **"Entrega"** (delivery) mode — NOT "Retirada" (pickup)
3. Fill in the address form using the values loaded from `.env`:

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

**Important**: Enter CEP first and wait a moment — MenuDino may auto-fill street/neighborhood/city from the CEP. Only fill those fields manually if they weren't auto-populated.

4. If `OBSERVATIONS` is set in `.env`, fill in the observations/notes field
5. Take a screenshot to verify the address is correct

If the address is rejected (e.g., "fora da area de entrega"), inform the user and stop.

---

## Step 7: Select Payment

1. Find the payment method section
2. Select payment **"Na entrega"** (upon delivery) — NOT online payment
3. Choose **"Cartao de Credito"** as the payment method
4. **Never** select PIX, Dinheiro (cash), or online payment options
5. Take a screenshot to verify payment selection

---

## Step 8: Final Confirmation

1. Read the complete order summary from the page using `read_page` or `get_page_text`
2. Present the final summary to the user:

```
📋 Final Order Summary:
Items: [list with prices]
Subtotal: R$[subtotal]
Delivery fee: R$[fee]
Total: R$[total]

Payment: Cartao de Credito na entrega
Delivery to: [address summary]
```

3. Ask: **"Should I confirm this order? (yes/no)"**
4. **CRITICAL: Wait for the user to explicitly say "yes" before proceeding.**
5. Only after receiving "yes":
   - Click the finalize/confirm order button
   - Take a screenshot of the confirmation/success page
   - Report the order number if visible
6. If the user says "no" or wants to change something, go back to the relevant step.

---

## Error Handling

- **Restaurant closed**: Inform the user of operating hours (SEG-SEX 09:30–14:00, SAB 10:30–14:00, no Sunday) and stop immediately
- **Item not found**: Tell the user which item wasn't found, ask for an alternative
- **Item sold out**: Inform the user and suggest alternatives from the same category
- **Buffet options unavailable**: Read today's available options and present them to the user
- **Address rejected**: Inform the user their address may be outside the delivery area, stop
- **Unexpected popup/modal**: Try to dismiss it (look for X or close buttons). If stuck, take a screenshot and ask the user for help
- **Page not loading**: Refresh once with `navigate` to the same URL. If still broken, report to user
- **Cart discrepancy**: If cart doesn't match the order, show what's different and ask user how to proceed
