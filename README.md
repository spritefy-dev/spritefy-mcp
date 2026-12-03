<p>
  <a href="https://spritefy.com"><img src="docs/spritefy-logo.png" width="96" alt="Spritefy"></a>
</p>

# Spritefy MCP server

Make game assets from your AI app: sprites and sprite animations, tilesets, UI, backgrounds, 3D models (including PS1-style low-poly characters and props), VFX, music and voice. Then export them for Unity, Unreal, Godot, GameMaker or as plain files.

[Spritefy](https://spritefy.com) is an AI game asset generator. This repository is the public listing for its MCP server. The server is hosted by Spritefy, so there is nothing to install or host yourself.

<p>
  <img src="docs/examples.png" alt="A pixel-art crossbowman, a painted mage, a pixel-art potion and a pixel-art castle tileset made with Spritefy">
</p>
<p>
  <img src="docs/fire-vfx.webp" width="160" alt="A looping pixel-art fire effect made with Spritefy">
</p>

- **Endpoint:** `https://mcp.spritefy.com/mcp` (Streamable HTTP)
- **Sign-in:** OAuth with your Spritefy account. Clients that cannot sign in send an API key header instead.
- **Official MCP Registry:** `com.spritefy/spritefy`
- **Docs:** https://spritefy.com/mcp

## Connect

### Claude

Open Settings, Connectors, choose **Add custom connector** and paste the endpoint. Then sign in to Spritefy.

### Claude Code

```bash
claude mcp add --transport http spritefy https://mcp.spritefy.com/mcp
```

Then type `/mcp`, choose spritefy and sign in.

### Codex

```bash
codex mcp add spritefy --url https://mcp.spritefy.com/mcp
```

Sign in to Spritefy in the browser window that opens.

### ChatGPT

Open Settings, Apps & Connectors, and turn on developer mode under Advanced. Create a connector, paste the endpoint and sign in to Spritefy.

### Cursor and other clients with an API key

Create an API key under MCP access in the Spritefy app (https://spritefy.com/mcp), then add:

```json
{
  "mcpServers": {
    "spritefy": {
      "url": "https://mcp.spritefy.com/mcp",
      "headers": {
        "x-spritefy-mcp-key": "<your Spritefy MCP API key>"
      }
    }
  }
}
```

Any client that supports a remote HTTP MCP server can connect, as long as it can sign in with OAuth or send a custom header.

## Main tools

- `generate_visual_asset` creates 3D objects, characters, materials, tiles, UI and backgrounds. With `modelStyle: "psx"` it makes PS1-style low-poly models.
- `generate_animation_asset` creates animation clips and VFX.
- `generate_audio_asset` creates music, speech and voice audio.
- `get_generation_result` polls a generation and loads the finished asset.
- `list_asset_exports` lists every downloadable file for an asset: 3D models, GIFs, spritesheets, videos, audio, material maps and metadata.
- `get_asset_export_manifest` returns an export plan for Unity, Unreal, Godot, GameMaker or plain downloads.
- `pixelate_vfx_export` turns a VFX spritesheet into exact 16×16, 32×32 or 64×64 pixel frames.
- `list_asset_library` and `get_asset` read your Spritefy asset library.

The server also has tools for projects, palettes and the asset library. Your client lists all of them after you connect.

## Prompts

Clients that show MCP prompts (for example as slash commands) get these ready-made workflows:

- `character_with_walk_cycle` makes a pixel-art or 2D character and animates it with a walk cycle.
- `tileset_for_level` makes a tileset for a level theme.
- `pixel_vfx` makes a looping VFX and turns it into 16, 32 or 64 pixel frames.
- `psx_model` makes a PS1-style low-poly 3D character or prop.
- `game_music` makes a music track for a scene.
- `export_for_engine` gets the files and import steps for Unity, Unreal, Godot, GameMaker or plain downloads.

## Resources

- `spritefy://guides/workflow` explains how to generate, wait and export, and what each export file role means.
- `spritefy://reference/asset-types` lists asset kinds and output modes.
- `spritefy://reference/animation-presets` lists the ready-made character animations.
- `spritefy://reference/generation-capabilities` lists every generation the server offers.

## Example prompts

```text
Generate a stylized 3D potion bottle prop, then list every export for the generated asset.
```

```text
Generate a looping fireball VFX animation, wait for the result, then return the GIF, spritesheet and manifest.
```

```text
Generate a pixel fireball VFX, wait for the result, then call pixelate_vfx_export with its assetId and pixelSize 32.
```

```text
For this assetId, call get_asset_export_manifest with engine "godot" and summarize the files and import steps.
```

## Credits

Generations use your Spritefy credits, the same as in the app. If there are not enough credits, nothing starts and the assistant gets a link to the plans. Plans: https://spritefy.com/pricing

## Links

- Website: https://spritefy.com
- MCP docs: https://spritefy.com/mcp
- Terms: https://spritefy.com/terms
- Privacy: https://spritefy.com/privacy-policy

## License

The config and docs in this repository are under the [MIT license](LICENSE). The Spritefy service is covered by the [Spritefy terms](https://spritefy.com/terms). The Spritefy name, logo and the example images in `docs/` are not part of the license.
