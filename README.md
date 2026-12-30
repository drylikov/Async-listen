# Async-listen

<a href="https://github.com/drylikov/Async-listen/actions/workflows/ci.yml"><img src="https://github.com/drylikov/Async-listen/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a>
<a href="tsconfig.json"><img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript"></a>
<a href="https://github.com/drylikov/Async-listen/actions/workflows/ci.yml"><img src="https://github.com/drylikov/Async-listen/actions/workflows/ci.yml/badge.svg" alt="CI"></a>

Promisify `server.listen` for your HTTP/HTTPS/TCP server.

## Install

```sh
npm install async-listen
# or
pnpm add async-listen
```

## Usage

```typescript
import listen from 'async-listen';
import { createServer } from 'http';

async function main() {
  const port = 3000;
  const server = createServer();
  const address = await listen(server, port);
  console.log(address); // => URL('[http://127.0.0.1:3000](http://127.0.0.1:3000)')
}

main().catch(console.error);
```

## Development

```sh
pnpm install
pnpm run build
pnpm test
```

## License

[MIT](./LICENSE) © [Denis Rylikov](https://github.com/drylikov)
