# Design Templates MCP Server

A Model Context Protocol (MCP) server that exposes design templates as resources.

## Setup

1. Install dependencies:
```bash
npm install
```

2. Build the project:
```bash
npm run build
```

3. Run the server:
```bash
npm start
```

Or in development mode with auto-rebuild:
```bash
npm run dev
```

## Templates Available

- case-study-template.md
- journey-map-template.md
- persona-template.md
- prototype-presentation-template.md
- research-plan-template.md
- usability-test-plan-template.md
- wireframe-template.md

## Configuration

To use this server with Claude or other MCP clients, configure it in your client settings with:
        
        ```json
        {
          "mcpServers": {
            "design-templates": {
              "command": "node",
              "args": ["build/index.js"]
            }
          }
        }
        ```
`
## Development

The server is built with TypeScript and uses the MCP SDK. Source files are in the `src/` directory and compiled to `build/`.
