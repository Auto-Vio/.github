# AutoVio

**AI-Powered Video Generation Pipeline**

Transform text prompts into professional videos using AI. No video editing skills required.

## What is AutoVio?

<p align="center">
  <img src="https://raw.githubusercontent.com/Auto-Vio/autovio/main/AutoVio-Gif.gif" alt="AutoVio Demo" width="800">
</p>

AutoVio is an open-source platform that automates video production for developers and content creators. Write a prompt or a few lines of code, and AutoVio's AI pipeline generates scenarios, images, and videos automatically.

**Perfect for:**
- Product demos and feature announcements
- Marketing videos and social media content
- Tutorial and explainer videos
- Automated video workflows

## How It Works

```
Text Prompt → LLM (Scenario) → Image AI → Video AI → Professional Video
```

1. **Describe** what you want in plain text
2. **Generate** scene-by-scene scenarios with AI
3. **Create** images and videos automatically
4. **Edit** in the timeline editor with overlays
5. **Export** your final video

## Repositories

| Repository | Description |
|------------|-------------|
| [**autovio**](https://github.com/Auto-Vio/autovio) | Core platform - React frontend + Express backend |
| [**autovio-mcp**](https://github.com/Auto-Vio/autovio-mcp) | MCP server for Claude, Cursor, and AI assistants |
| [**autovio-docs**](https://github.com/Auto-Vio/autovio-docs) | Documentation site (Astro Starlight) |

## Key Features

- **Text-to-Video API** - Generate videos programmatically
- **Multi-Provider Support** - Gemini, OpenAI, Claude integration
- **MCP Server** - Use with Claude Desktop, Cursor, or any MCP client
- **Timeline Editor** - Fine-tune with overlays, transitions, audio
- **Template System** - Reusable branding and layouts
- **Self-Hosted** - Run on your own infrastructure

## Quick Start

```bash
# Clone and install
git clone https://github.com/Auto-Vio/autovio.git
cd autovio
bun install

# Configure environment
cp .env.example .env
# Edit .env with your API keys

# Start development
bun run dev
```

## Integrations

AutoVio works with your favorite AI tools:

- **Claude Desktop** - Generate videos through conversation
- **Cursor** - Create product demos while coding
- **N8N / Make** - Automate video workflows
- **OpenCode / Openclaw** - Mobile video generation

## Tech Stack

- **Frontend:** React, Vite, TailwindCSS
- **Backend:** Express, MongoDB, TypeScript
- **AI:** Google Gemini, OpenAI, Anthropic Claude
- **MCP:** Model Context Protocol for AI integration

## License

AutoVio is available under the [Polyform Noncommercial License](https://polyformproject.org/licenses/noncommercial/1.0.0/). Free for personal and non-commercial use. Contact us for commercial licensing.

---

**[Documentation](https://github.com/Auto-Vio/autovio-docs)** · **[Get Started](https://github.com/Auto-Vio/autovio#installation)** · **[MCP Server](https://github.com/Auto-Vio/autovio-mcp)**
