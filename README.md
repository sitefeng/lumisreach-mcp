# LumisReach MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-sitefeng-lumisreach-mcp-266f7d4b/badge.svg)](https://www.tensorblock.co/mcp/servers/github-sitefeng-lumisreach-mcp-266f7d4b)

Give your AI agent a phone. LumisReach runs a hosted [MCP](https://modelcontextprotocol.io) server that lets Claude, Cursor and other MCP clients place AI phone calls, hold AI text conversations and read what was said.

There is nothing to install. This repository holds the setup instructions; the server itself is a hosted service made by [LumisReach](https://www.lumisreach.com).

| | |
| --- | --- |
| Endpoint | `https://mcp.lumisreach.com/mcp` |
| Transport | Streamable HTTP |
| Sign-in | API key, or OAuth on `https://mcp.lumisreach.com/mcp/claude` |
| Registry name | `com.lumisreach/lumisreach` |
| Full documentation | https://docs.lumisreach.com/api-reference/mcp |

## Before you connect

1. Create a [LumisReach account](https://www.lumisreach.com/pricing).
2. Create an API key under **Settings → Developer API**.
3. Add a payment method under **Settings → Billing**. Reading data is free. Calls, texts and phone numbers cost money.

## Connect

### Claude Code

```bash
claude mcp add --transport http lumisreach https://mcp.lumisreach.com/mcp \
  --header "Authorization: Bearer $LUMISREACH_API_KEY"
```

With OAuth instead of a key (calls and texts only):

```bash
claude mcp add --transport http lumisreach https://mcp.lumisreach.com/mcp/claude
```

### Cursor

Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "lumisreach": {
      "url": "https://mcp.lumisreach.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

### Other clients

Use the endpoint above with the header `Authorization: Bearer YOUR_API_KEY`.

## Main tools

| Tool | What it does |
| --- | --- |
| `start_ai_phone_call` | Calls one or more numbers and talks toward a goal you set, with retries |
| `start_ai_text_conversation` | Opens a text thread and answers replies until the goal is met |
| `send_quick_text` | Sends one text exactly as written |
| `get_quick_action_status` | Reports progress and the outcome of a call or text job |
| `cancel_quick_action` | Stops the remaining calls and replies of a job |
| `setup_ai_phone_number` | Buys a number and sets up the AI agent that answers it |
| `list_calls`, `get_call` | Read past calls with transcripts and summaries |
| `list_messages` | Reads sent and received texts |
| `ask_lincoln` | Hands a whole task to Lincoln, the AI agent in your workspace |

The [documentation](https://docs.lumisreach.com/api-reference/mcp) lists every tool.

To load fewer tools, name the groups you need in the address, for example `https://mcp.lumisreach.com/mcp/voice,settings`.

## Example

> Call +1 415 555 0123 and find out whether they still want the quote. Try twice if nobody answers.

The agent starts the call with `start_ai_phone_call`, then checks `get_quick_action_status` until the job is done and reads back a summary.

## Good to know

- These tools reach real people and spend real money. Keep your client's approval prompts on for calls, texts and number purchases.
- Keep your API key out of shared config files and repositories.
- Current prices: https://docs.lumisreach.com/api-reference/quick-agent-actions#pricing

## Help

Contact [support](https://www.lumisreach.com/support) or join the [Discord](https://discord.gg/JZ8FWrPAnD).
