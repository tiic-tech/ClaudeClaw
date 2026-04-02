---
name: typescript-gateway
description: TypeScript/Node.js patterns for building communication gateways, WebSocket servers, and plugin systems.
origin: ClaudeClaw
---

# TypeScript Gateway Development

TypeScript patterns and best practices for ClaudeClaw gateway development.

## Project Setup

### TypeScript Configuration
```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "lib": ["ES2022"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

### Package Scripts
```json
{
  "scripts": {
    "build": "tsc",
    "dev": "tsx watch src/index.ts",
    "test": "vitest",
    "test:coverage": "vitest --coverage",
    "lint": "eslint src/",
    "typecheck": "tsc --noEmit"
  }
}
```

## WebSocket Server Pattern

```typescript
import { WebSocketServer, WebSocket } from 'ws';
import http from 'http';

interface Client {
  ws: WebSocket;
  id: string;
  authenticated: boolean;
}

export class GatewayServer {
  private server: http.Server;
  private wss: WebSocketServer;
  private clients = new Map<string, Client>();
  
  constructor(private port: number = 0) {
    this.server = http.createServer();
    this.wss = new WebSocketServer({ server: this.server });
  }
  
  start(): Promise<number> {
    return new Promise((resolve) => {
      this.wss.on('connection', (ws, req) => {
        const clientId = crypto.randomUUID();
        const client: Client = { ws, id: clientId, authenticated: false };
        
        this.clients.set(clientId, client);
        
        ws.on('message', (data) => this.handleMessage(client, data));
        ws.on('close', () => this.clients.delete(clientId));
        
        this.sendToClient(client, { type: 'connected', clientId });
      });
      
      this.server.listen(this.port, () => {
        const address = this.server.address();
        resolve(typeof address === 'object' ? address.port : this.port);
      });
    });
  }
  
  private handleMessage(client: Client, data: Buffer): void {
    try {
      const message = JSON.parse(data.toString());
      // Route message to appropriate handler
    } catch (error) {
      this.sendError(client, 'Invalid message format');
    }
  }
  
  broadcast(message: unknown): void {
    const payload = JSON.stringify(message);
    this.clients.forEach(client => {
      if (client.authenticated) {
        client.ws.send(payload);
      }
    });
  }
  
  private sendToClient(client: Client, message: unknown): void {
    client.ws.send(JSON.stringify(message));
  }
  
  private sendError(client: Client, error: string): void {
    this.sendToClient(client, { type: 'error', message: error });
  }
  
  stop(): void {
    this.wss.close();
    this.server.close();
  }
}
```

## Plugin System Pattern

```typescript
// types.ts
export interface ChannelPlugin {
  name: string;
  version: string;
  platforms: string[];
  init(config: PluginConfig): Promise<void>;
  start(): Promise<void>;
  stop(): Promise<void>;
  sendMessage(target: string, content: MessageContent): Promise<void>;
  onMessage(callback: MessageCallback): void;
}

export interface PluginConfig {
  [key: string]: unknown;
}

export type MessageContent = string | { text: string; attachments?: Attachment[] };
export type MessageCallback = (message: IncomingMessage) => void;

// plugin-loader.ts
export class PluginLoader {
  private plugins = new Map<string, ChannelPlugin>();
  
  async load(pluginPath: string): Promise<ChannelPlugin> {
    const module = await import(pluginPath);
    const plugin = module.default || module;
    
    if (!this.isValidPlugin(plugin)) {
      throw new Error(`Invalid plugin: ${pluginPath}`);
    }
    
    this.plugins.set(plugin.name, plugin);
    return plugin;
  }
  
  get(name: string): ChannelPlugin | undefined {
    return this.plugins.get(name);
  }
  
  getAll(): ChannelPlugin[] {
    return Array.from(this.plugins.values());
  }
  
  private isValidPlugin(obj: unknown): obj is ChannelPlugin {
    return typeof obj === 'object' && obj !== null &&
      'name' in obj && 'version' in obj &&
      'init' in obj && 'start' in obj && 'stop' in obj;
  }
}
```

## Error Handling Pattern

```typescript
export class GatewayError extends Error {
  constructor(
    message: string,
    public code: string,
    public recoverable: boolean = true
  ) {
    super(message);
    this.name = 'GatewayError';
  }
}

export function withRetry<T>(
  fn: () => Promise<T>,
  options: { maxRetries: number; delay: number }
): Promise<T> {
  return new Promise((resolve, reject) => {
    let attempts = 0;
    
    const attempt = async () => {
      try {
        resolve(await fn());
      } catch (error) {
        attempts++;
        
        if (attempts >= options.maxRetries) {
          reject(error);
        } else {
          setTimeout(attempt, options.delay * Math.pow(2, attempts));
        }
      }
    };
    
    attempt();
  });
}
```

## Testing Patterns

```typescript
import { describe, it, expect, beforeEach, afterEach } from 'vitest';
import { WebSocket } from 'ws';
import { GatewayServer } from './gateway-server';

describe('GatewayServer', () => {
  let server: GatewayServer;
  let port: number;
  
  beforeEach(async () => {
    server = new GatewayServer();
    port = await server.start();
  });
  
  afterEach(() => {
    server.stop();
  });
  
  it('accepts WebSocket connections', async () => {
    const ws = new WebSocket(`ws://localhost:${port}`);
    
    await new Promise((resolve) => {
      ws.on('open', resolve);
    });
    
    expect(ws.readyState).toBe(WebSocket.OPEN);
    ws.close();
  });
  
  it('sends connection confirmation', async () => {
    const ws = new WebSocket(`ws://localhost:${port}`);
    
    const message = await new Promise((resolve) => {
      ws.on('message', (data) => resolve(JSON.parse(data.toString())));
    });
    
    expect(message).toMatchObject({ type: 'connected' });
    ws.close();
  });
});
```