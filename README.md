# VOOPA Signal Labs MCP

Connect ChatGPT, Claude or your own agent to a Signal Labs workspace. Ask the assistant to turn a written product proposition, price comparison, or message into a research brief and a Signal Credits quote.

**Availability.** The private ChatGPT preview currently supports quotes. Ask [Signal Labs support](https://signal.voopacorp.com/signal-lab/mcp/support) for access and client registration. Study execution and general client onboarding are pending end-to-end testing.

**Remote server.** `https://signal.voopacorp.com/api/signal-lab/mcp`

**Transport.** MCP Streamable HTTP over HTTPS with Signal Labs OAuth.

## Connect

| Client | Setup |
| --- | --- |
| ChatGPT | Open the VOOPA Signal Labs plugin installation link provided with your preview invitation. Select **Connect** and sign in with your Signal Labs account. |
| Claude | Go to **Customize → Connectors → Add custom connector**. Paste the server URL, select OAuth and use **Your own OAuth client** with an approved registration. See [Claude’s setup guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp). |
| Claude skill | After connecting, go to **Customize → Skills → Create skill → Upload a skill** and choose the [Signal Labs Claude skill ZIP](./voopa-signal-labs-claude-skill.zip). See [Claude’s skill guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude). |
| Other MCP clients | Add the HTTPS URL as a remote Streamable HTTP server. Use your approved OAuth client and its exact redirect URI. A client with a custom OAuth implementation should use Authorization Code with S256 PKCE and send the full MCP URL as the OAuth resource. |

Your connected workspace determines which markets, artifact formats and digital minds are available. Approved client credentials belong in the host’s configuration or secret manager.

## Try it in chat

> Test a refillable travel mug that signals when the coffee is cool enough to drink. Use four digital minds in the UAE, USA and France. Show me the quote first. Once I approve the study and it completes, summarize the differences and give me the Signal Labs PDF.

The assistant can ask a follow-up when the decision, prices, alternatives or panel are unclear. Signal Labs shows the credit quote before you approve a study. Preparing a quote is free. After approval, the study runs in your workspace and a saved report is available there.

## Agent tool flow

| Tool | Purpose |
| --- | --- |
| `get_capabilities` | Look up eligible market labels, formats, panel sizes and named digital minds. |
| `prepare_study` | Submit a brief and study parameters. Send a new `requestId` UUID for each new request and reuse it for a retry of the same configuration. If `canConfirm` is false, end at the quote. |
| `get_study_status` | Check the same `studyId` after the user approves the quote. |
| `get_study_results` | Read the machine-readable report from `structuredContent`. Summarize it in chat, return it as JSON, or offer `pdfUrl` when available. The PDF uses the Signal Labs website session. |
| `list_user_studies` | Find completed reports visible to the connected workspace. |

Example input for `prepare_study` after checking capabilities:

```json
{
  "requestId": "c6721c67-0ac8-4ed8-bd7d-ada726811be3",
  "study": {
    "kind": "concept",
    "artifact": "Product proposition",
    "brief": "Assess a refillable travel mug that signals when the coffee is cool enough to drink. What proof would make this benefit credible?",
    "markets": ["UAE", "USA", "France"],
    "panelSize": 4
  }
}
```

For specific digital minds, use the references returned by `get_capabilities` as `mindRefs` in place of `panelSize`.

Signal Labs findings are synthetic and directional. Use them to choose follow-up experiments.

[Website setup guide](https://signal.voopacorp.com/signal-lab/mcp) · [Support](https://signal.voopacorp.com/signal-lab/mcp/support) · [Privacy](https://signal.voopacorp.com/privacy)
