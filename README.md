# Looma for Claude

Claude plugin for [Looma](https://heylooma.com), the inventory, sales and profit tracker for secondhand resellers.

*Nederlands staat hieronder.*

## What it does

- **Connects Claude to your Looma account** (MCP server, signed in with your own Looma login). Claude can see your stock, sales and statistics, record sales, mark items as listed on a marketplace and prepare listings.
- **Skills**
  - `business-review`: analyses sales, profit and stock and gives concrete advice (what sells, what has been in stock too long, what to relist, discount or bundle).
  - `prepare-listings`: fills in listings for products that do not have one yet, based on your notes and photos.
  - `vinted-drafts`: puts Looma listings on Vinted as **drafts** in your own browser. You review each draft and click *Upload* yourself.

Creating and publishing listings needs the Looma Listings add-on. Stock, sales and statistics work with every Looma plan.

## Install

In Claude Code:

```
/plugin marketplace add matthijssm/looma-claude-plugin
/plugin install looma@looma
```

The first time Claude uses a Looma tool, it asks you to sign in to Looma and allow access. You can revoke that access at any time in Looma.

Prefer not to use the plugin? Add the connector by hand: in Claude go to Settings > Connectors > Add custom connector and use
`https://zmebpwuqzxilbitwjdfn.supabase.co/functions/v1/mcp-server`.

## Good to know

- Claude asks before changes that affect money or cannot be undone (recording or undoing a sale, deleting).
- `vinted-drafts` uses the same web requests as Vinted's own upload form, from your own logged-in browser. It only saves drafts, never publishes, never types passwords and never bypasses captchas. Vinted can change this at any time and may restrict automated use: you stay responsible for your Vinted account. When it does not work, Claude falls back to filling in the form.
- Looma is not affiliated with Vinted or Anthropic.

---

## Nederlands

Met deze plugin koppel je Claude aan je Looma-account. Claude kan dan je voorraad, verkopen en statistieken bekijken en analyseren, verkopen registreren, listings voorbereiden en ze als **concept** op Vinted zetten. Op *Uploaden* klik je altijd zelf.

Installeren in Claude Code:

```
/plugin marketplace add matthijssm/looma-claude-plugin
/plugin install looma@looma
```

Bij het eerste gebruik log je in bij Looma en kies je *Toestaan*. Intrekken kan altijd in Looma.
