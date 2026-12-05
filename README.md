# Monipix Photo Restoration (`monipix-photo-restoration`)

Restore old, scratched, faded, or monochrome photos with archival damage repair, face detail recovery, optional colorization, and 2x/4x output.

Powered by **Monipix** Remote MCP (`https://photo-restoration.plugins.monipix.com/mcp`) with OAuth 2.1 + PKCE dynamic discovery — works across **Gemini CLI**, **Google Antigravity**, **Claude Code**, **Cursor**, and **Codex**.

## Install

### Gemini CLI
```bash
gemini extensions install https://github.com/monipix/ai-photo-restoration-skill
```

### Google Antigravity
```bash
agy plugin install https://github.com/monipix/ai-photo-restoration-skill
```

### Direct Remote MCP
```json
{
  "mcpServers": {
    "monipix-photo-restoration": {
      "url": "https://photo-restoration.plugins.monipix.com/mcp"
    }
  }
}
```

## Example Prompts
- `Restore this scratched 1950s black-and-white family portrait and add natural period colorization`
- `Repair the fold creases and faded tones on this vintage photo without altering facial identity`
- `Open Monipix Photo Restoration Studio to check restoration levels, models, and recent restorations`

## Links
- Product page: https://monipix.com/tools/ai-photo-editor
- Organization: https://github.com/monipix
- Privacy Policy: https://monipix.com/privacy
- Terms of Service: https://monipix.com/terms
