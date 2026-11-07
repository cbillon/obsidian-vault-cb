---
link: https://mcp-explained.com/
site: MCP Explained
excerpt: Every MCP message on the wire, step by step. Transports, auth, tools,
  sampling, tasks, tool search and codemode. By Runlayer.
slurped: 2026-11-06T08:23
title: "MCP Explained: how the Model Context Protocol works"
---

Model Context Protocol

## What is MCP?

An open standard for connecting AI apps to the tools and data they use. A server says what it can do, the app shows that to the model, and when the model wants something the app calls the server and hands the result back.

Host

the AI app you use: Claude, Cursor, ChatGPT, an agent

Server

a small program exposing tools, data or prompts

Model

decides what to use; never talks to a server directly

Not REST

JSON-RPC over stdin/stdout or one HTTP endpoint, and servers can talk back

Not just JSON-RPC

JSON-RPC is the envelope. MCP defines what goes in it: the methods, capability negotiation, transports and auth

or jump to [Tools](https://mcp-explained.com/#tools) · [the spec time machine](https://mcp-explained.com/#transports@2024-11-05) · [Break it](https://mcp-explained.com/#poisoning)

Spec

| #   | From | To  | Method | Info |
| --- | ---- | --- | ------ | ---- |
