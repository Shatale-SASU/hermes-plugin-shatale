# Shatale for Hermes

Let your Hermes agent buy for you through your Shatale account. Hermes asks Shatale for a purchase, Shatale checks it
against the limits you set, waits for your approval in Shatale when you asked to be asked, and gives Hermes a Shatale
card that can pay for that purchase, up to the amount you approved. Hermes then pays on the shop's page.

Tested on Hermes Agent v1.0.0.

This package is configuration only (`plugin.json` + `mcp.json`). It adds Shatale's hosted MCP server,
`https://mcp.shatale.com` (Streamable HTTP), to Hermes. There is no local code and no key or secret in it.

## Install

From the Hermes plugin catalog (Hermes 1.0 or newer):

```bash
hermes plugins install shatale --enable
```

This installs the version Nous reviewed and shows its disclosure. `hermes plugins update shatale` moves you to the next reviewed version.

Installing straight from this repository (`hermes plugins install Shatale-SASU/hermes-plugin-shatale --enable`) gets the latest commit, which Nous has not reviewed. Use it only to try a change before it reaches the catalog.

## Sign in

Shatale signs Hermes in with OAuth through Shatale's own Hermes client. The client id and the loopback port of that
client are not in this package, because a package's server entry cannot carry them. You get them from your Shatale
account:

1. Open the Shatale web cabinet, [app.shatale.com](https://app.shatale.com), go to **Connected apps** and press
   **Connect Hermes**. This is only in the web cabinet; the Shatale phone app does not have it.
2. Copy the line it shows. It starts with `shatale:` and holds the server address, `auth: oauth` and an `oauth:` block
   with the client id and `redirect_port`. It carries no timeout. Optional: add `timeout: 900` under `shatale:` (beside
   `url:`) — the limit of one tool call, so a call that waits for your approval is not cut off at Hermes' default of
   300 seconds. A `timeout:` inside the `oauth:` block is a different limit: how long `hermes mcp login` waits for you
   to finish signing in (also 300 seconds by default).
3. Paste it under `mcp_servers:` in Hermes' `config.yaml`, two spaces in, as the page says. A server you configure
   this way takes the place of the package's own entry and keeps the package's `trust: untrusted`.
4. Sign in:

   ```bash
   hermes mcp login shatale
   ```

   Hermes opens a Shatale page in your browser. Sign in: you see what the agent will be able to do, set
   its monthly spending limit and when it must ask you first, and press **Allow**. Hermes stores and refreshes the token.

> **Sign in only with the line from your account.** If you run `hermes mcp login shatale` without it, Hermes
> registers itself with Shatale as an unlisted app, and Shatale grants such an app less: it cannot make
> purchases, reveal a card or ask for shop credentials.

**Hermes in Docker.** After sign-in Shatale sends the browser back to `http://127.0.0.1:<redirect_port>/callback`
(`redirect_port` is the port in your line, 47821). A browser on your computer cannot reach that address inside a
container unless the port is published (`-p 127.0.0.1:47821:47821`). Without it, Hermes asks you to paste the
address the browser ended on.

**Paying on a shop's page.** Hermes fills the shop's card form with its browser tool, and in Hermes that tool exists
only when the terminal toolset is on (`hermes tools enable terminal`). The terminal lets Hermes run commands on your
computer, so we recommend running Hermes in Docker. While a purchase is being paid, Hermes holds that purchase's card
number, expiry and CVV in its session.

## Tools

The server takes the person and the agent from your sign-in. It serves these tools (whether a given call is allowed is
decided by Shatale, per call, from your grant and limits):

| Tool | What it does |
|---|---|
| `search_merchants`, `get_merchant_details` | Search Shatale's merchant catalog. |
| `list_mcc_codes` | List merchant category codes used in spending limits. |
| `request_purchase` | Ask Shatale for a purchase. Shatale answers with a status: allowed, blocked by your limits, or waiting for your approval. |
| `await_purchase_approval` | Wait for your answer in Shatale (you answer in Shatale, not in Hermes). |
| `get_purchase_status`, `cancel_purchase` | Read or cancel a purchase. |
| `get_checkout_customer`, `get_checkout_cardholder` | The buyer and cardholder details to put in the shop's form. |
| `get_shipping_address` | Your delivery address, only for a purchase that needs shipping and only while it is being paid. Every read is shown in your account. |
| `reveal_card` | The number, expiry and CVV of the Shatale card that can pay for this purchase, up to the amount you approved. Every reveal is recorded. |
| `request_temporary_credentials`, `get_credential_status`, `get_credential_emails` | A relay email and password for a shop that needs an account, and the emails that shop sends to it. |

The package marks the server `untrusted`, so Hermes asks you before every Shatale tool call (Once, Session or Always)
and refuses them in unattended runs (cron, the messaging gateway).

## Disclosure

- Hosted-only connector. Every tool call goes to `mcp.shatale.com`, which passes it to the Shatale API with your
  token.
- **Real money.** With a live Shatale account, purchases spend real money from the card you chose, within your limits
  and approvals. Shatale holds and charges in euros. A shop priced in another currency is converted: you approve the amount in euros at the current rate, with a small margin for rate moves.
- **Card data in Hermes.** `reveal_card` returns the full card number, expiry and CVV of the card that pays for the
  purchase. Hermes keeps tool calls and results in its session history (`state.db` in your Hermes home), so that card's
  details are stored there too.
- **Personal data.** `get_checkout_customer` returns your name and email, and `get_shipping_address` your delivery
  address, to fill a shop's form. Both reach the model you run Hermes with.
- **Emails from shops.** `get_credential_emails` returns emails sent by shops to a relay address. Their content comes
  from outside senders and is untrusted.
- Sign-in uses OAuth; Hermes stores and refreshes the token. The package stores no credentials and runs no local
  code, shell command or background process. No telemetry.
- The tool set is served by the remote server at runtime and is not covered by the pinned commit.

## Known limitations

- If you ask Hermes to cancel a purchase that has already been paid, Shatale refuses, but Hermes may wrongly suggest checking your key. Check the purchase in the Shatale app instead and do not retry.
- Rarely, a purchase can stay under review, and Hermes cannot start a new one until it is resolved. Write to support@shatale.com and we will sort it out.

To disconnect Hermes, press **Disconnect** next to it in **Connected apps**. It loses access at once.

Support: [support@shatale.com](mailto:support@shatale.com) · The hosted server's source: [Shatale-SASU/shatale-mcp-server](https://github.com/Shatale-SASU/shatale-mcp-server)
