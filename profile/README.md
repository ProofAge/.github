# ProofAge

Identity and age verification for websites and apps. Your user takes a photo of their ID document and a live selfie. ProofAge reads the document, checks that the selfie is live and that both faces match, and sends you the decision by webhook. Passports, ID cards, driver's licenses and residence permits from 190+ countries are accepted. Where a selfie is enough, ProofAge can estimate age from the face alone.

**Pay as you go, billed monthly:** you pay only for the verifications you use, with no subscription and no monthly minimum. A new account gets 500 free live verifications that never expire, and test workspaces are always free.

[Website](https://proofage.net) · [Docs](https://docs.proofage.net) · [Pricing](https://proofage.net/pricing) · [Sign up](https://app.proofage.net/register) · [Live demo](https://demo.proofage.net)

## Included in every account

There are no paid add-ons. Every account gets:

- **White label:** the flow shows your logo and colors, on your own domain or embedded in your page.
- **Team security:** single sign-on with Google, Microsoft or your own SAML provider, two-factor authentication that administrators can require, team roles and multiple workspaces.
- **Audit log:** who opened verification data, what was changed and who signed in.
- **Repeat accounts blocked:** a face blocklist, a device blocklist and duplicate detection keep banned users from coming back with a new email or document.
- **Free face re-verification:** a selfie check that the same person is back, before a payout or after account recovery.

## Privacy and GDPR

- Hosting and AI analysis run in the EU by default, with no fallback to AI models in the US. Verification photos, documents and face data are never used to train models.
- You choose per workspace how much is kept. In Private mode, photos and document data are deleted right after the decision. In Protected mode, they are kept for the retention period you set.
- A [Data Processing Agreement](https://proofage.net/dpa) under GDPR Article 28, with standard contractual clauses. Details on the [security page](https://proofage.net/security).

## Server SDKs

| Language | Package | Repository |
| --- | --- | --- |
| Node.js | [`@proofage/node`](https://www.npmjs.com/package/@proofage/node) | [node-client](https://github.com/ProofAge/node-client) |
| Python | [`proofage`](https://pypi.org/project/proofage/) | [python-sdk](https://github.com/ProofAge/python-sdk) |
| Go | [`github.com/ProofAge/go-sdk`](https://pkg.go.dev/github.com/ProofAge/go-sdk) | [go-sdk](https://github.com/ProofAge/go-sdk) |
| Ruby | [`proofage`](https://rubygems.org/gems/proofage) | [ruby-sdk](https://github.com/ProofAge/ruby-sdk) |
| PHP | [`proofage/php-sdk`](https://packagist.org/packages/proofage/php-sdk) | [php-sdk](https://github.com/ProofAge/php-sdk) |
| Laravel | [`proofage/laravel-client`](https://packagist.org/packages/proofage/laravel-client) | [laravel-client](https://github.com/ProofAge/laravel-client) |

Each SDK signs requests, verifies webhook signatures and retries safely. All of them follow one [SDK standard](https://github.com/ProofAge/sdk-standard) and run its shared test cases.

## Store plugins

- **WordPress and WooCommerce:** [on wordpress.org](https://wordpress.org/plugins/proofage-age-verification/), source in [wordpress-plugin](https://github.com/ProofAge/wordpress-plugin)
- **PrestaShop:** [prestashop-plugin](https://github.com/ProofAge/prestashop-plugin)
- **Shopify:** [setup guide](https://docs.proofage.net/integration/plugins/shopify)

## For AI assistants and app builders

The hosted [ProofAge MCP server](https://proofage.net/mcp-server) lets Claude, ChatGPT, Cursor and other MCP clients integrate ProofAge into your app, look up verifications and handle support requests. You sign in with your ProofAge account; there are no keys to paste. The plugin for Claude Code and Cursor is in [mcp](https://github.com/ProofAge/mcp).

ProofAge also works in apps built with [Lovable, Bolt, v0, Replit, base44 and other AI app builders](https://proofage.net/developers#app-builders). Ask the builder's agent to add identity or age verification: it writes the backend function that starts a verification, the button that opens it and the webhook handler that records the result. In Lovable, Bolt, v0 and Replit the agent connects to the MCP server; in other builders you paste the prompt from the [AI app builders guide](https://docs.proofage.net/integration/ai-app-builders).

## Contact

support@proofage.net · sales@proofage.net
