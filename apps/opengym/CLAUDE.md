# openGym

- **MCP switch**: Runtipi has no Compose profiles, so `opengym-mcp` always runs, on port 3101. `OPENGYM_MCP` is `0` or `1` and sets the web container's `MCP_PORT` to `310${OPENGYM_MCP}`. When it is off, nginx finds nothing on 3100 and answers upstream's "MCP is off" 503. Keep the option values numeric and the port at 3101.
- **Client address**: the web image drops `CF-Connecting-IP` unless `CF_CONNECTING_IP` names an nginx variable. `OPENGYM_VISITOR_IP` holds that name without the `$`.
