<p align="center">
  <a href="https://www.send.io">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/send-io/.github/main/profile/assets/send-io-logo-on-black.svg">
      <img alt="send.io" src="https://raw.githubusercontent.com/send-io/.github/main/profile/assets/send-io-logo-on-cream.svg" width="220">
    </picture>
  </a>
</p>

<p align="center"><strong>Email for apps and AI agents.</strong></p>

<p align="center">
  <a href="https://www.send.io">Website</a> ·
  <a href="https://developer.send.io/docs">Docs</a> ·
  <a href="https://developer.send.io/docs/api">API reference</a> ·
  <a href="https://www.send.io/pricing">Pricing</a> ·
  <a href="https://www.send.io/blog">Blog</a> ·
  <a href="https://x.com/sendioio">X</a> ·
  <a href="https://www.linkedin.com/company/sendsend">LinkedIn</a>
</p>

send.io is an email platform for developers and teams. Send transactional email over an API or SMTP, run broadcasts and automations, receive email, and give AI agents their own inboxes. One credit balance covers all of it.

## Send your first email

```bash
npm install @sendio/node
```

```ts
import { Sendio } from '@sendio/node';

const sendio = new Sendio('mx_123456789');

const { data, error } = await sendio.emails.send({
  from: 'Acme <onboarding@yourdomain.com>',
  to: ['delivered@send.io'],
  subject: 'Hello from send.io',
  html: '<strong>It works!</strong>',
});
```

Create an API key in the [dashboard](https://app.send.io). The full reference is at [developer.send.io/docs/api](https://developer.send.io/docs/api).

## SDKs

| Language | Repository | Package |
| --- | --- | --- |
| Node.js and TypeScript | [sendio-node](https://github.com/send-io/sendio-node) | `@sendio/node` on npm |
| Python | [sendio-python](https://github.com/send-io/sendio-python) | `sendio` on PyPI |
| PHP | [sendio-php](https://github.com/send-io/sendio-php) | `sendio/sendio-php` on Packagist |
| Laravel | [sendio-laravel](https://github.com/send-io/sendio-laravel) | `sendio/sendio-laravel` on Packagist |
| Ruby | [sendio-ruby](https://github.com/send-io/sendio-ruby) | `sendio` on RubyGems |
| Go | [sendio-go](https://github.com/send-io/sendio-go) | `github.com/send-io/sendio-go` |
| Java | [sendio-java](https://github.com/send-io/sendio-java) | `io.send:sendio-java` on Maven Central |
| .NET | [sendio-dotnet](https://github.com/send-io/sendio-dotnet) | `Sendio` on NuGet |
| Rust | [sendio-rust](https://github.com/send-io/sendio-rust) | `sendio` on crates.io |
| Elixir | [sendio-elixir](https://github.com/send-io/sendio-elixir) | `sendio` on Hex |

## Tools

- **[CLI](https://github.com/send-io/cli)**: `sendio`, one binary for sending email and managing domains, templates, contacts, broadcasts and webhooks. `npm i -g @sendio/cli`. [Docs](https://developer.send.io/docs/cli)
- **MCP server**: use send.io from Claude, Cursor, VS Code and other AI assistants. Hosted at `https://api.send.io/mcp`, or run it locally with `npx -y @sendio/cli mcp serve`. Listed in the official MCP registry as `io.send/mcp`. [Docs](https://developer.send.io/docs/mcp)
- **[Agent skills](https://github.com/send-io/agent-skills)**: instruction packs that teach a coding agent the API, the CLI, the MCP server, agent inboxes and migrations.
- **[Terraform provider](https://github.com/send-io/terraform-provider-sendio)**: domains, webhooks, templates and contacts as code.
- **[GitHub Action](https://github.com/send-io/setup-sendio)**: installs the CLI on any runner.
- **[n8n node](https://github.com/send-io/n8n-nodes-sendio)**: send.io in n8n workflows. [Docs](https://developer.send.io/docs/integrations/n8n)

## Moving from another provider

send.io accepts the API formats of Resend, SendGrid, Mailgun, Postmark, Mailchimp, Brevo, Mailjet and Amazon SES, so you can keep your code and point it at send.io. The migration guides are in the [docs](https://developer.send.io/docs/integrations).

Side by side comparisons: [Resend](https://www.send.io/compare/resend-alternative) · [SendGrid](https://www.send.io/compare/sendgrid-alternative) · [Mailchimp](https://www.send.io/compare/mailchimp-alternative) · [Mailgun](https://www.send.io/compare/mailgun-alternative) · [Postmark](https://www.send.io/compare/postmark-alternative) · [Brevo](https://www.send.io/compare/brevo-alternative) · [Mailjet](https://www.send.io/compare/mailjet-alternative)
