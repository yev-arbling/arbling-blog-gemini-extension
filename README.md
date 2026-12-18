# Arbling Blog — Official Gemini CLI Extension

Connect Gemini CLI (`0.71.1` or later) to your Arbling workspace's blog engine (`https://api.arbling.com/api/mcp/blog`): run the seven-question blog setup, pull buyer topics from your Google Search Console import, order articles from your workspace allowance (monthly plan grants or, for eligible workspaces, one-off Article packs purchased in the [Arbling cabinet](https://arbling.com/app/articles#article-packs)), approve revisions, and create first WordPress drafts.

## Install

```bash
gemini extensions install https://github.com/yev-arbling/arbling-blog-gemini-extension
```

During installation, Gemini CLI prompts with hidden input for your **Arbling blog key** (`blog:write` or `blog:read`) and stores it in your system keychain:

1. Sign in at <https://arbling.com/app/settings/snippet?connect=blog#mcp-read-keys>
2. Choose **Blog setup and articles (`blog:write`)** (or **Blog read-only (`blog:read`)**) and create a key.
3. Paste the key at the Gemini CLI prompt.

For account audits, PDF reports, and site verification status, install [`arbling-gemini-extension`](https://github.com/yev-arbling/arbling-gemini-extension).

- Blog Cabinet & Article packs: <https://arbling.com/app/articles#article-packs>
- Documentation: <https://arbling.com/help/connect-ai-assistant#blog-mcp>
- Privacy Policy: <https://arbling.com/privacy>
- Support: `hi@arbling.com`
