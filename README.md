# Build and deploy a custom MCP server

Dec 30, 2026 · @Swapnil

This guide takes you from an empty folder to a FastMCP server that runs locally in Claude Desktop, then on Railway as a custom connector. Commands are for Windows PowerShell.

## Prerequisites

- **uv** for Python project and package management
- **VS Code**, with the `code` command available in the terminal
- **Node.js**, needed for `npx` and the MCP Inspector
- **Git** and a GitHub account
- **Claude Desktop** and a Railway account

## 1. Set up the project

1. Check that uv is installed and note where it lives. You need this path in step 3.

```powershell
uv --version
where.exe uv
```

2. Create the project folder and open it in VS Code. Run the remaining commands in the VS Code terminal.

```powershell
mkdir pw-genai-mcp-server-dev
cd pw-genai-mcp-server-dev
code .
```

3. Initialise the project, add FastMCP and activate the virtual environment.

```powershell
uv init .
uv add fastmcp
.venv\Scripts\Activate.ps1
```

If PowerShell blocks the activation script, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once, then activate again.

4. Verify the FastMCP installation.

```powershell
fastmcp version
```

## 2. Add the server code

Replace the contents of `main.py` with this starter server, then swap in your own tools. It uses STDIO on your machine and HTTP when a `PORT` variable is set, as it is on Railway.

```python
import os

from fastmcp import FastMCP

mcp = FastMCP("my-mcp-server")


@mcp.tool
def add(a: int, b: int) -> int:
    """Add two numbers."""
    return a + b


@mcp.tool
def greet(name: str) -> str:
    """Greet a person by name."""
    return f"Hello, {name}!"


if __name__ == "__main__":
    port = os.environ.get("PORT")
    if port:
        # Hosted: serve over HTTP at /mcp
        mcp.run(transport="http", host="0.0.0.0", port=int(port))
    else:
        # Local: use STDIO
        mcp.run()
```

## 3. Test locally and connect Claude Desktop

1. Test the tools in the MCP Inspector. Open the local link it prints, connect, and run a tool.

```powershell
npx @modelcontextprotocol/inspector uv run python main.py
```

2. To run the server on its own, use the command below. It waits silently for a client; press Ctrl+C to stop it.

```powershell
uv run fastmcp run main.py
```

3. In Claude Desktop, open **Settings > Developer > Edit Config**. Add the server inside `mcpServers`, keeping any entries already there.

```json
{
  "mcpServers": {
    "my-mcp-server": {
      "command": "C:\\Users\\Personal\\anaconda3\\Scripts\\uv.exe",
      "args": [
        "run",
        "--directory",
        "C:\\Users\\Personal\\Documents\\pw-genai-mcp-server-dev",
        "python",
        "main.py"
      ]
    }
  }
}
```

Set `command` to your `where.exe uv` result and the directory to your project folder. Keep the double backslashes. Then quit Claude Desktop fully, including from the system tray, and reopen it.

## 4. Push to GitHub

Create an empty repository on GitHub, without a README. Export the dependencies to `requirements.txt`, then commit and push.

```powershell
uv export --no-hashes --no-dev --no-emit-project -o requirements.txt
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/vikashishere/pw-genai-mcpserver-deploy.git
git push -u origin main
```

The `.gitignore` created by `uv init` already excludes `.venv`. Never commit API keys or `.env` files. Run the export again whenever you add a package.

## 5. Deploy to Railway and add the connector

1. Sign up at [railway.com](https://railway.com) with GitHub.
2. Create a project from your GitHub repository and deploy it.
3. Click the service card, then **Settings > Networking > Generate Domain**. If asked for a port, use the one shown in the deploy logs.
4. Add `/mcp` to the domain to get your server URL, for example `https://genai-mcpserver-deploy-production.up.railway.app/mcp`.
5. In Claude, open **Customize > Connectors** and click **Add custom connector**. Enter a name and the URL, then click **Add**.
6. Start a new chat and ask Claude to use one of your tools, such as “add 4 and 5 with my MCP server”.

The Free plan allows one custom connector ([Claude docs](https://claude.com/docs/connectors/custom/add-unlisted)).

> ⚠️ This server has no sign-in, so anyone with the URL can call its tools. Add [authentication](https://gofastmcp.com/docs/deployment/http) before exposing private data or actions that change things.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Server missing in Claude Desktop | JSON syntax, both paths, and a full restart |
| Railway reports no start command | `main.py` is in the repository root and was pushed |
| Railway URL returns an application error | Deploy logs, and that the domain’s port matches the server’s |
| Connector will not connect | URL uses `https` and ends in `/mcp` |
| Missing module on Railway | Export `requirements.txt` again, commit and push |
