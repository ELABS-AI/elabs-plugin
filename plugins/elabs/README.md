# E-Labs plugin

Make images with [E-Labs](https://www.elabsai.com) from your coding assistant. Ask for a picture, see the price, and approve the order in your browser. The assistant cannot approve an order for you, and failed work costs nothing. Finished pictures are also saved in your private E-Labs Gallery.

You need an E-Labs account. Orders use your E-Labs plan or prepaid balance. For now apps can order pictures with FLUX.1 Schnell; all other models are in [E-Labs Studio](https://www.elabsai.com/studio).

## Install

**Claude Code**

```
claude plugin marketplace add ELABS-AI/elabs-plugin
claude plugin install elabs@elabs-ai
```

Then type `/mcp` in Claude Code, choose elabs and sign in.

**Codex**

```
codex plugin marketplace add ELABS-AI/elabs-plugin
codex plugin add elabs@elabs-ai
codex mcp login elabs
```

The last line opens E-Labs in your browser so you can sign in. Then start `codex`.

**Any other app that supports MCP**: add this address and sign in when your browser opens.

```
https://www.elabsai.com/api/mcp
```

Step by step guides: https://www.elabsai.com/features/connect/

## Try it

> Make a picture of a red panda in a silver jacket watching fireworks over a snowy city. Show me the price first.

## Disconnect

In E-Labs, open Account, then Connected apps.

## Help

support@elabsai.com · [Privacy](https://www.elabsai.com/privacy) · [Terms](https://www.elabsai.com/terms)

The code in this repository is under the MIT licence. The E-Labs service has its own terms. The E-Labs name and logo are not part of the licence.
