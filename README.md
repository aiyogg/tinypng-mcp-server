## MCP server for TinyPNG

Updated fork of [aiyogg/tinypng-mcp-server](https://github.com/aiyogg/tinypng-mcp-server) with current dependencies (MCP SDK 1.32, tinify 2.0, zod 4) and security fixes (supply-chain audit clean).

[![smithery badge](https://smithery.ai/badge/@aiyogg/tinypng-mcp-server)](https://smithery.ai/server/@aiyogg/tinypng-mcp-server) [![MseeP.ai Security Assessment Badge](https://mseep.net/mseep-audited.png)](https://mseep.ai/app/aiyogg-tinypng-mcp-server)

<a href="https://glama.ai/mcp/servers/@aiyogg/tinypng-mcp-server">
  <img width="380" height="200" src="https://glama.ai/mcp/servers/@aiyogg/tinypng-mcp-server/badge" alt="tinypng-mcp-server MCP server" />
</a>

### Usage

### Install from npm (recommended for MCP clients)

No clone required — the client starts the server via `npx`:

```json
{
  "mcpServers": {
    "tinypng": {
      "command": "npx",
      "args": ["-y", "@dimasites/tinypng-mcp-server"],
      "env": {
        "TINYPNG_API_KEY": "your-tinypng-api-key"
      }
    }
  }
}
```

### Use `bun` or `node` to run the server

1. Install dependencies and build

```bash
pnpm i
pnpm build
```

2. Edit the `mcp.json` file

```json
{
  "mcpServers": {
    "tinypng": {
      "command": "bun", // or "node"
      "args": ["/path/to/tinypng-mcp-server/src/index.ts"], // or "dist/index.js"
      "env": {
        "TINYPNG_API_KEY": "your-tinypng-api-key"
      }
    }
  }
}
```

### Installing via Smithery

To install TinyPNG MCP Server for Claude Desktop automatically via [Smithery](https://smithery.ai/server/@aiyogg/tinypng-mcp-server):

```bash
npx -y @smithery/cli install @aiyogg/tinypng-mcp-server --client claude
```

### Tools

1. Compress local image

```js
{
  name: 'compress_local_image',
  description: 'Compress a local image file',
  inputSchema: {
    type: 'object',
    properties: {
      imagePath: {
        type: 'string',
        description: 'The ABSOLUTE path to the image file to compress',
        example: '/Users/user/Downloads/image.jpg',
      },
      outputPath: {
        type: 'string',
        description: 'The ABSOLUTE path to save the compressed image file',
        example: '/Users/user/Downloads/image_compressed.jpg',
      },
      outputFormat: {
        type: 'string',
        description: 'The format to save the compressed image file',
        enum: SUPPORTED_IMAGE_TYPES,
        example: 'image/jpeg',
      },
      preserveMetadata: {
        type: 'array',
        description: 'The metadata to preserve in the image file',
        items: {
          type: 'string',
          enum: ['copyright', 'creation', 'location'],
        },
      },
    },
    required: ['imagePath'],
  },
}
```

2. Compress remote image

```js
{
  name: 'compress_remote_image',
  description: 'Compress a remote image file by giving the URL of the image',
  inputSchema: {
    type: 'object',
    properties: {
      imageUrl: {
        type: 'string',
        description: 'The URL of the image file to compress',
        example: 'https://example.com/image.jpg',
      },
      outputPath: {
        type: 'string',
        description: 'The ABSOLUTE path to save the compressed image file',
        example: '/Users/user/Downloads/image_compressed.jpg',
      },
      outputFormat: {
        type: 'string',
        description: 'The format to save the compressed image file',
        enum: SUPPORTED_IMAGE_TYPES,
        example: 'image/jpeg',
      },
    },
    required: ['imageUrl'],
  },
}
```

3. Resize image

```js
{
  name: 'resize_image',
  description: 'Resize an image file',
  inputSchema: {
    type: 'object',
    properties: {
      imagePath: {
        type: 'string',
        description: 'The ABSOLUTE path to the image file to resize',
        example: '/Users/user/Downloads/image.jpg',
      },
      outputPath: {
        type: 'string',
        description: 'The ABSOLUTE path to save the resized image file',
        example: '/Users/user/Downloads/image_thumbnail.jpg',
      },
      method: {
        type: 'string',
        description: 'The method describes the way your image will be resized.',
        enum: ['scale', 'fit', 'cover', 'thumb'],
        default: 'fit',
        example: 'fit',
      },
      width: {
        type: 'number',
        description: 'The width to resize the image to',
        example: 1024,
      },
      height: {
        type: 'number',
        description: 'The height to resize the image to',
        example: 1024,
      },
    },
    required: ['imagePath', 'width', 'height'],
  },
}
```