# MailMergic MCP server

PDF mail merge from your AI assistant. [MailMergic](https://mailmergic.com) fills PDF, Word and Excel templates with the rows of a spreadsheet and creates one document per row: certificates, letters, invoices, labels, name badges, donation receipts and filled-in PDF forms. This remote MCP server lets Claude, ChatGPT and other MCP clients use your MailMergic account from a chat.

This repository contains documentation only. The server is hosted by MailMergic; there is nothing to install or run.

| | |
|---|---|
| Server URL | `https://api.mailmergic.com/v1/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth 2.1 with PKCE and dynamic client registration (no API key) |
| Registry name | `com.mailmergic/mailmergic` ([Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=mailmergic)) |
| Documentation | https://mailmergic.com/ai-assistants |

## Connect

**Claude:** Settings → Connectors → Add custom connector. Name it MailMergic and paste the server URL.

**ChatGPT:** open chatgpt.com/plugins, click the plus button, then Add custom MCP server. Name it MailMergic and paste the server URL.

**Other MCP clients:** add `https://api.mailmergic.com/v1/mcp` as a remote server. The client discovers the sign-in endpoints from the server's 401 response (RFC 9728 protected-resource metadata) and registers itself.

When you connect, MailMergic shows which app is asking, where you return to after you click Allow, and what the app will be able to do. You can disconnect at any time in MailMergic under Integrations → Connected apps.

Menu names in ChatGPT and Claude change from time to time. If a step looks different, look for "connectors", "apps" or "plugins" in the settings.

## What you need

- A MailMergic account. A free plan is available; [create one here](https://my.mailmergic.com).
- A template set up in MailMergic: a PDF, Word or Excel file with the place for each detail marked. Templates are designed in the MailMergic web app, not in the chat.
- For test emails: a sender address added and confirmed in MailMergic.

Each document uses one credit from your MailMergic plan, the same as in MailMergic itself. A test email uses one credit too. The assistant asks you before it creates documents or sends a test email.

## Tools

| Tool | Permission | What it does |
|---|---|---|
| `list_templates` | See templates | Your templates with their fields and attached data |
| `get_template` | See templates | One template's fields, data columns, unmatched fields and remaining credits |
| `upload_data_file` | Change templates | Attach a spreadsheet: a file the client passes on, or a public https or Google Sheets link (up to 25 MB) |
| `create_upload_link` | Change templates | A one-time upload page, valid for 30 minutes, for clients that do not pass files on (for example Claude) |
| `set_recipient_data` | Change templates | Attach rows typed in the chat (up to 500 rows and 50 columns) |
| `preview_row` | See templates | A picture of the first page for one row of data |
| `start_merge` | Generate documents | Create all documents (uses credits) |
| `get_merge_status` | Generate documents | Progress and download links, valid for one hour |
| `list_senders` | Send email | Your sender addresses and whether they are confirmed |
| `send_test_email` | Send email | Email one filled-in document to yourself (uses one credit) |

Sending to a whole list, designing templates and marking fields happen in the MailMergic web app, so you can see everything before it goes out.

## Example prompts

- "Show me my MailMergic templates."
- "Use my certificate template with this list and show me a preview of the first row."
- "Create the certificates and give me the download link."
- "Send me a test email of the invoice for row 3."

## Privacy

The assistant receives only what it asks for in your conversation: template names and details, the column names of your list, one preview picture, and download links. MailMergic does not use your data to train AI models. Details: [privacy policy](https://mailmergic.com/privacy).

## Support

Write to support@mailmergic.com.

MailMergic is made by MailMergic GmbH, Eschborn, Germany. [Terms](https://mailmergic.com/terms) · [Privacy](https://mailmergic.com/privacy)

## License

The contents of this repository (documentation and registry entry) are under the [MIT License](LICENSE). The hosted MailMergic service is not open source; using it is subject to the [Terms](https://mailmergic.com/terms).
