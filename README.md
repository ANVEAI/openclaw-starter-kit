# OpenClaw Starter Kit

[![OpenClaw](https://img.shields.io/badge/OpenClaw-Ready-blue?style=flat-square)](https://openclaw.ai)
[![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)]()
[![Last Update](https://img.shields.io/github/last-commit/ANVEAI/openclaw-starter-kit?style=flat-square&label=Last%20update)](https://github.com/ANVEAI/openclaw-starter-kit/commits/main)

> Build your first OpenClaw skill in 5 minutes. Starter templates, examples, and best practices for creating AI-powered automations.

[OpenClaw](https://openclaw.ai) is a locally-running AI assistant. **Skills** extend its capabilities — allowing OpenClaw to interact with external services, automate workflows, and perform specialized tasks.

This starter kit gets you from zero to a working skill in minutes.

---

## 🎙️ Want Voice AI? Try AnveVoice

> Add voice assistants to your website with zero coding.

```bash
# Install the voice AI skill
clawhub install anvevoice
```

**What you get:**
- 🤖 AI voice bot for your website
- 🎙️ Natural conversations (not robotic chat)
- 📊 Analytics on visitor conversations
- 🔧 Works with any MCP client

**Start here:** [anvevoice.com](https://anvevoice.com) • [Documentation](https://anvevoice.com/help)

---

## Contents

- [Quick Start](#quick-start)
- [What is a Skill?](#what-is-a-skill)
- [Project Structure](#project-structure)
- [Your First Skill](#your-first-skill)
- [Adding Tools](#adding-tools)
- [Testing Your Skill](#testing-your-skill)
- [Publishing to ClawHub](#publishing-to-clawhub)
- [Examples](#examples)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

---

## Quick Start

### Prerequisites

- Node.js 18+ installed
- OpenClaw CLI: `npm install -g openclaw`

### Create Your Skill (30 seconds)

```bash
# Clone this starter kit
git clone https://github.com/ANVEAI/openclaw-starter-kit.git my-skill
cd my-skill

# Install dependencies
npm install

# Test the example skill
openclaw skills test . --input "hello"
```

✅ **You now have a working skill!**

---

## What is a Skill?

A **Skill** is a package that adds capabilities to OpenClaw:

```
my-skill/
├── SKILL.md          # Skill definition and documentation
├── package.json      # Node.js dependencies
└── src/
    └── index.js      # Skill implementation
```

**Skills can:**
- 🔧 Execute tools (APIs, commands, calculations)
- 📊 Query data (databases, files, web)
- 🤖 Trigger automations (scheduled tasks, webhooks)
- 🔗 Integrate services (Slack, GitHub, databases)

---

## Project Structure

```
openclaw-starter-kit/
├── SKILL.md                 # Main skill definition
├── README.md               # This file
├── package.json            # Dependencies
├── LICENSE                 # MIT License
├── .gitignore             # Git ignore rules
├── examples/              # Example skills
│   ├── basic-tool/       # Simple tool example
│   ├── api-integration/  # External API example
│   └── mcp-server/       # MCP-compatible server
└── templates/            # Starter templates
    ├── minimal/          # Bare minimum skill
    ├── tool-based/       # Tool-focused skill
    └── full-featured/    # Complete skill template
```

---

## Your First Skill

### Step 1: Define Your Skill (SKILL.md)

```yaml
---
name: my-first-skill
description: "A simple greeting skill that says hello"
metadata:
  openclaw.requires.env:
    - OPTIONAL_API_KEY
  emoji: "👋"
  version: "1.0.0"
  author: "Your Name"
  license: "MIT"
  tags:
    - example
    - greeting
---

# My First Skill

Say hello to users with a personalized greeting.

## Tools

### say_hello

Greet a user by name.

```javascript
// Example usage
say_hello({ name: "Alice" })
// Returns: "Hello, Alice! 👋"
```

**Parameters:**
- `name` (string, optional): Name to greet. Defaults to "World".

**Returns:** Greeting message.
```

### Step 2: Implement the Tool

Create `src/index.js`:

```javascript
module.exports = {
  tools: [
    {
      name: "say_hello",
      description: "Greet a user by name",
      parameters: {
        type: "object",
        properties: {
          name: {
            type: "string",
            description: "Name to greet",
            default: "World"
          }
        }
      },
      handler: async ({ name }) => {
        return {
          success: true,
          data: `Hello, ${name}! 👋`
        };
      }
    }
  ]
};
```

### Step 3: Test It

```bash
openclaw skills test . --input "say_hello with { name: 'Alice' }"
```

**Expected output:**
```
Hello, Alice! 👋
```

✅ **Your first skill works!**

---

## Adding Tools

### API Integration Tool

```javascript
{
  name: "fetch_weather",
  description: "Get current weather for a city",
  parameters: {
    type: "object",
    properties: {
      city: { type: "string", description: "City name" }
    },
    required: ["city"]
  },
  handler: async ({ city }) => {
    const response = await fetch(
      `https://api.weather.com/v1/current?city=${city}`
    );
    const data = await response.json();
    
    return {
      success: true,
      data: {
        city: data.city,
        temperature: data.temp,
        condition: data.condition
      }
    };
  }
}
```

### File Operation Tool

```javascript
{
  name: "read_file",
  description: "Read contents of a file",
  parameters: {
    type: "object",
    properties: {
      path: { type: "string", description: "File path to read" }
    },
    required: ["path"]
  },
  handler: async ({ path }) => {
    const fs = require('fs');
    const content = fs.readFileSync(path, 'utf8');
    return { success: true, data: content };
  }
}
```

### Database Tool

```javascript
{
  name: "query_database",
  description: "Execute a SQL query",
  parameters: {
    type: "object",
    properties: {
      query: { type: "string", description: "SQL query to execute" }
    },
    required: ["query"]
  },
  handler: async ({ query }) => {
    const { Client } = require('pg');
    const client = new Client({ connectionString: process.env.DATABASE_URL });
    await client.connect();
    
    const result = await client.query(query);
    await client.end();
    
    return { success: true, data: result.rows };
  }
}
```

---

## Testing Your Skill

### Local Testing

```bash
# Test specific tool
openclaw skills test . --input "say_hello with { name: 'Test' }"

# Interactive mode
openclaw skills test . --interactive

# With environment variables
MY_API_KEY=xxx openclaw skills test . --input "fetch_data"
```

### Automated Testing

Create `test/skill.test.js`:

```javascript
const skill = require('../src/index');

describe('My Skill', () => {
  test('say_hello works', async () => {
    const result = await skill.tools[0].handler({ name: 'Test' });
    expect(result.data).toBe('Hello, Test! 👋');
  });
});
```

Run tests:
```bash
npm test
```

---

## Publishing to ClawHub

### Step 1: Prepare for Publishing

```bash
# Ensure all files are committed
git add .
git commit -m "Ready for publishing"

# Tag a version
git tag v1.0.0
git push origin v1.0.0
```

### Step 2: Submit to ClawHub

1. Go to [clawhub.ai/submit](https://clawhub.ai/submit)
2. Enter your GitHub repository URL
3. Fill in skill details
4. Submit for review

### Step 3: Install Your Skill

Once approved:
```bash
clawhub install my-first-skill
```

---

## Examples

### Example 1: Basic Tool (`examples/basic-tool/`)

A minimal skill with one tool. Perfect for learning.

```bash
cd examples/basic-tool
openclaw skills test . --input "echo with { message: 'Hello' }"
```

### Example 2: API Integration (`examples/api-integration/`)

Integrates with a third-party API (JSONPlaceholder).

```bash
cd examples/api-integration
openclaw skills test . --input "get_user with { id: 1 }"
```

### Example 3: MCP Server (`examples/mcp-server/`)

Full MCP-compatible server with multiple tools.

```bash
cd examples/mcp-server
openclaw skills test . --input "list_tools"
```

---

## Best Practices

### ✅ Do

- **Document everything** — Clear descriptions help OpenClaw use your tools correctly
- **Validate inputs** — Check parameters before processing
- **Handle errors gracefully** — Return meaningful error messages
- **Use environment variables** — For API keys and configuration
- **Keep tools focused** — One tool should do one thing well
- **Return structured data** — JSON objects are easier to work with
- **Test thoroughly** — Test edge cases and error conditions

### ❌ Don't

- **Hardcode secrets** — Use environment variables
- **Return raw errors** — Wrap them in user-friendly messages
- **Make tools too complex** — Split complex operations into multiple tools
- **Forget about rate limits** — Handle API rate limiting
- **Ignore permissions** — Respect file system and network boundaries

### Security Checklist

- [ ] No hardcoded API keys or passwords
- [ ] Input validation on all parameters
- [ ] Rate limiting for external APIs
- [ ] File access restricted to allowed directories
- [ ] No execution of arbitrary code
- [ ] Sensitive data not logged

---

## Troubleshooting

### "Skill not found"

```bash
# Ensure you're in the skill directory
pwd  # Should show /path/to/my-skill

# Check SKILL.md exists
ls -la SKILL.md
```

### "Tool not executing"

```bash
# Check for syntax errors
node -c src/index.js

# Test the handler directly
node -e "require('./src/index').tools[0].handler({name:'Test'}).then(console.log)"
```

### "Environment variable not set"

```bash
# Set the variable
export MY_API_KEY=your_key_here

# Or use a .env file
echo "MY_API_KEY=your_key" > .env
```

### "ClawHub submission rejected"

Common reasons:
- Missing or incomplete SKILL.md
- No LICENSE file
- Hardcoded secrets in code
- Tests failing
- Description unclear

---

## Next Steps

1. ✅ **Build your first skill** — Start with the basic example
2. ✅ **Add more tools** — Expand your skill's capabilities
3. ✅ **Test thoroughly** — Ensure reliability
4. ✅ **Publish to ClawHub** — Share with the community
5. ✅ **Promote your skill** — Share on social media, blog posts

---

## Resources

- [OpenClaw Documentation](https://docs.openclaw.ai)
- [ClawHub Registry](https://clawhub.ai)
- [Skill Development Guide](https://docs.openclaw.ai/skills)
- [MCP Protocol](https://modelcontextprotocol.io)
- [AnveVoice Example](https://github.com/ANVEAI/openclaw-skill) — Production skill example

---

## Community

- **Discord:** [discord.gg/openclaw](https://discord.gg/openclaw)
- **Forum:** [community.openclaw.ai](https://community.openclaw.ai)
- **Twitter:** [@openclawai](https://twitter.com/openclawai)

---

## Contributing

Found a bug or want to improve the starter kit?

1. Fork this repository
2. Create a branch: `git checkout -b my-feature`
3. Commit changes: `git commit -am 'Add feature'`
4. Push: `git push origin my-feature`
5. Submit a pull request

---

<p align="center">
  <b>Happy skill building! 🚀</b><br>
  <sub>Starter kit by <a href="https://anvevoice.com">AnveVoice</a> — Voice AI for OpenClaw</sub>
</p>
