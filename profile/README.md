# ProofAge

Identity and age verification for websites and apps. The person photographs an ID document and takes a live selfie. ProofAge reads the document, checks that the selfie is live and that the two faces match, and sends you the decision by webhook. Passports, ID cards, driver's licenses and residence permits from 190+ countries are accepted. Where a selfie is enough, ProofAge can estimate age from the face alone.

You pay per verification, billed monthly, with no subscription and no monthly minimum. A new account gets 500 free live verifications that never expire, and test workspaces are always free.

[Website](https://proofage.net) · [Docs](https://docs.proofage.net) · [Pricing](https://proofage.net/pricing) · [Sign up](https://app.proofage.net/register) · [Live demo](https://demo.proofage.net)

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
