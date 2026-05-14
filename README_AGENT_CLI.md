# 🤖 Provider-Agnostic AI Agent CLI

A clean, minimal CLI tool that works with **any** AI provider: OpenAI, Anthropic, Groq, or custom APIs like Ollama.

## ✨ Features

- ✅ **Provider agnostic** - Switch between providers with a single flag
- ✅ **3 simple inputs** - Provider, model, API key
- ✅ **No Anthropic bloat** - Pure CLI, no dependencies on Anthropic internals
- ✅ **Interactive & non-interactive modes** - Chat or single queries
- ✅ **Type-safe TypeScript** - Full type definitions
- ✅ **Zero auth complexity** - Direct API key input
- ✅ **Works with local APIs** - Ollama, LM Studio, vLLM

## 🚀 Quick Start

### Installation

```bash
git checkout provider-agnostic-cli
bun install
```

### Basic Usage

```bash
# Interactive mode with OpenAI
bun run start -- run -p openai -m gpt-4 -k sk-... -i

# Single query with Anthropic
bun run start -- run -p anthropic -m claude-3-opus-20240229 -k sk-ant-... -q "What is AI?"

# Test connection
bun run start -- test -p groq -m mixtral-8x7b-32768 -k gsk-...

# List available providers
bun run start -- providers

# Local Ollama
bun run start -- run -p custom -m llama2 -k dummy -u http://localhost:11434/v1 -i
```

## 📦 Supported Providers

| Provider | Models | Endpoint |
|----------|--------|----------|
| **OpenAI** | gpt-4, gpt-3.5-turbo, gpt-4-turbo | https://api.openai.com/v1 |
| **Anthropic** | claude-3-opus, claude-3-sonnet, claude-3-haiku | https://api.anthropic.com/v1 |
| **Groq** | mixtral-8x7b-32768, llama2-70b-4096 | https://api.groq.com/openai/v1 |
| **Custom** | Any OpenAI-compatible API | User-specified |

## 🎯 Commands

### `run` - Run the AI agent

```bash
bun run start -- run [options]

Options:
  -p, --provider <provider>    AI Provider (openai, anthropic, groq, custom)
  -m, --model <model>          Model name
  -k, --api-key <key>          API Key
  -q, --query <query>          Single query (non-interactive mode)
  -i, --interactive            Interactive mode
  -u, --base-url <url>         Base URL (for custom providers)
  -s, --system <prompt>        Custom system prompt
```

### `test` - Test provider connection

```bash
bun run start -- test -p openai -m gpt-4 -k sk-...
```

### `providers` - List all available providers

```bash
bun run start -- providers
```

### `list-models` - List models for a provider

```bash
bun run start -- list-models -p anthropic
```

## 💡 Examples

### Interactive Chat with GPT-4
```bash
bun run start -- run -p openai -m gpt-4 -k sk-... -i
```

### Query Claude 3 Opus
```bash
bun run start -- run \
  -p anthropic \
  -m claude-3-opus-20240229 \
  -k sk-ant-... \
  -q "Explain quantum computing"
```

### Use Groq (Fast Inference)
```bash
bun run start -- run \
  -p groq \
  -m mixtral-8x7b-32768 \
  -k gsk-... \
  -i
```

### Local Ollama Instance
```bash
bun run start -- run \
  -p custom \
  -m llama2 \
  -k dummy \
  -u http://localhost:11434/v1 \
  -i
```

### Custom System Prompt
```bash
bun run start -- run \
  -p openai \
  -m gpt-4 \
  -k sk-... \
  -i \
  -s "You are an expert Python developer. Help users write clean, efficient code."
```

## 🔧 Environment Variables

You can set API keys as environment variables:

```bash
export API_KEY=sk-...
bun run start -- run -p openai -m gpt-4 -i
```

## 🏗️ Architecture

```
src/
├── providers/
│   ├── BaseProvider.ts          # Abstract base class
│   ├── OpenAIProvider.ts        # OpenAI implementation
│   ├── AnthropicProvider.ts     # Anthropic implementation
│   ├── GroqProvider.ts          # Groq implementation
│   ├── CustomProvider.ts        # Custom/Local API
│   └── ProviderFactory.ts       # Provider registry
├── cli/
│   ├── index.ts                 # CLI entry point
│   └── CLIEngine.ts             # Conversation engine
└── types/
    └── (Type definitions)
```

## 📝 How It Works

1. **ProviderFactory** creates the appropriate provider based on your input
2. **BaseProvider** defines the interface all providers must implement
3. **CLIEngine** manages the conversation history and message flow
4. Each provider formats requests/responses according to its API spec
5. Messages are kept in memory for conversation context

## 🔐 Security Notes

- **Never commit API keys** to version control
- Use environment variables for production
- Each provider handles authentication securely
- No data is logged or stored persistently

## 🛠️ Development

```bash
# Watch mode for development
bun run dev

# Type checking
bun run typecheck

# Build for production
bun run build
```

## 📚 Adding a New Provider

1. Create a new file: `src/providers/NewProvider.ts`
2. Extend `BaseProvider`:

```typescript
import { BaseProvider, Message, LLMResponse } from './BaseProvider';

export class NewProvider extends BaseProvider {
  getDefaultBaseURL(): string {
    return 'https://api.newprovider.com/v1';
  }

  getHeaders(): Record<string, string> {
    return {
      Authorization: `Bearer ${this.apiKey}`,
      'Content-Type': 'application/json',
    };
  }

  formatMessages(messages: Message[]): any {
    // Format messages for your provider
    return messages;
  }

  parseResponse(response: any): LLMResponse {
    // Parse response from your provider
    return {
      content: response.result,
      model: this.model,
      provider: 'newprovider',
      tokensUsed: response.tokens,
    };
  }
}
```

3. Register in `ProviderFactory.create()`
4. Add to `getAvailableProviders()`

## 📄 License

All original source code from the leaked Claude Code repository is property of [Anthropic](https://www.anthropic.com).

This provider-agnostic CLI implementation is a clean refactor with zero Anthropic dependencies.

## 🤝 Contributing

Feel free to add more providers or improve existing ones!

---

**Made with ❤️ for the community**
