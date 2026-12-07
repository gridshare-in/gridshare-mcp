# GridShare MCP connector

[![GridShare MCP connector](https://glama.ai/mcp/connectors/in.gridshare/gridshare/badges/score.svg)](https://glama.ai/mcp/connectors/in.gridshare/gridshare)

GridShare is a GPU cloud in India. Rent NVIDIA GPUs, RTX 3060 to RTX 5090, from ₹12/hr, billed per second. Pay by UPI or card with a GST invoice.

This connector lets your assistant read GridShare's public prices, which GPU models are free now and the ready apps, estimate a cost with GST, and give you a link that opens GridShare with the GPU and the app already chosen.

It cannot rent, stop or charge anything. Nothing is rented or charged until you pick a machine and confirm.

No sign-in or key is needed. Prices are in INR per GPU-hour, ex-GST.

- **Address:** `https://gridshare.in/mcp`
- **Transport:** Streamable HTTP
- **Auth:** none · **Read only:** yes
- **Official MCP Registry:** `in.gridshare/gridshare`
- **Guide:** https://gridshare.in/use-cases/ai-assistants

This repository holds no server code. The connector is hosted by GridShare; this repo has the address, client settings and the registry file.

## Add it

**Claude:** open Customize, then Connectors. Choose Add, then Add custom connector. Name it GridShare, paste the address, choose No sign-in and save.

**ChatGPT:** on the web, open Plugins, choose +, then Add custom MCP server. Name it GridShare, paste the address and choose no authentication. Custom servers are available on some ChatGPT plans.

**Claude Code:**

```bash
claude mcp add --transport http gridshare https://gridshare.in/mcp
```

**Cursor, VS Code and other apps that take a JSON config:**

```json
{"mcpServers": {"gridshare": {"url": "https://gridshare.in/mcp"}}}
```

## Tools

- **GridShare GPU prices:** every GPU model with its VRAM and its rate per hour.
- **Which GPUs are free now:** which GPU models can be rented right now.
- **Recommend a GPU:** GPUs with enough VRAM for a job, and which of them are free now.
- **Estimate a GPU cost:** the cost for a number of hours, with the 18% GST and the total.
- **GridShare ready apps:** the ready apps a GPU can start with, and the VRAM each needs.
- **Link to rent on GridShare:** a link that opens GridShare with the GPU and the app chosen.

## Things to ask

1. Which GridShare GPUs can run a 13B model, and which of them are free now?
2. What would an RTX 4090 on GridShare cost for 3 hours a day for a week, with GST?
3. I want to use ComfyUI. Give me a GridShare link with a GPU that suits it.
4. List GridShare's GPUs with 24 GB of VRAM or more and their rates.
5. Which ready apps can I start on a GridShare GPU for fine-tuning?

## Links

Website https://gridshare.in · Privacy https://gridshare.in/privacy · Terms https://gridshare.in/terms · Support support@gridshare.in (11 AM – 8 PM IST)

GridShare is run by Quartusbrain Ideas Private Limited, Chennai.
