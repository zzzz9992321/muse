# Source

- Service: Keenable (keenable.ai), hosted MCP server
- Endpoint: https://api.keenable.ai/mcp-public (keyless public tier, no account or API key)
- Docs: https://docs.keenable.ai/mcp-server
- Installed as: custom MCP client at ~/workspace/custom-connectors/custom.keenable/bin/client.py, adapted from the Muse MCP client template with credential handling removed for keyless use
- Verified on 2026-12-22: list-tools returned search_web_pages, fetch_page_content and get_billing; a test search and a test fetch of the official Keenable MCP page both succeeded
- Not installed: Monitors tools, OAuth sign-in, API key tier
