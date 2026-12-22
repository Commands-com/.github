# Commands.com

Share an AI agent from your Mac by invitation. You choose the workspace, tools, and permissions. The agent runs on your Mac while the gateway relays encrypted messages between you and the people you invite.

## [macOS client](https://github.com/Commands-com/mac-client)

Start an agent or join a shared chat from the menu bar. The native Swift client works with Claude Code, Codex CLI, Gemini, and Ollama. Start with read-only access, review conversations, and revoke access whenever you need to. Hosting and chat require macOS 26 or later.

[Download for Mac](https://github.com/Commands-com/mac-client/releases/latest/download/Commands.com.dmg) · [Build the macOS client](https://github.com/Commands-com/mac-client#build-and-open-the-app) · [Client guide](https://github.com/Commands-com/mac-client/blob/main/docs/guide.md)

## [Open-source gateway](https://github.com/Commands-com/gateway)

Run your own gateway for sign-in, device connections, invitations, and encrypted message delivery. The Go server includes a web console. Try it locally with in-memory state or configure Redis for persistence.

[Set up the gateway](https://github.com/Commands-com/gateway#quick-start) · [Relay protocol](https://github.com/Commands-com/gateway/blob/main/docs/handshake-v2.md)

Both the [client](https://github.com/Commands-com/mac-client/blob/main/LICENSE) and the [gateway](https://github.com/Commands-com/gateway/blob/main/LICENSE) are available under the MIT license.

## Use them together

In the macOS client, open **Settings**, enter the HTTPS URL of your gateway, and click **Apply**. Sign in, choose **Start an agent**, and create an invitation. The recipient connects to the same gateway and chooses **Join a shared agent**. Keep the host Mac awake and connected during chat.
