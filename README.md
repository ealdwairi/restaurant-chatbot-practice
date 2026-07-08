Restaurant Chatbot Practice
============================

This is a practice sandbox for building a restaurant ordering chatbot, modeled after a real take-home assessment. The goal is hands-on practice with the following pieces: wiring a chat UI (Next.js) to Claude via tool use; designing menu and order tools backed by structured data instead of hard-coded prompts; adding interactive UI in the chat using the MCP Apps extension; and deploying to a cloud provider.

Structure (planned)
====================

data/menu.json holds sample restaurant menu data: categories, items, prices, and customizations. The app folder will hold the Next.js chat app. A tools folder will hold menu and order tool definitions. An mcp-app folder will hold MCP Apps UI resources for menu, cart, and checkout views.

Reference material
====================

Official MCP Apps spec and SDK: github.com/modelcontextprotocol/ext-apps

Anthropic Next.js chat scaffold reference: github.com/anthropics/claude-quickstarts, customer-support-agent folder.

Plan
=====

Step one is defining menu and order tool schemas against data/menu.json. Step two is wiring a basic chat loop using the Claude API with those tools. Step three is adding MCP Apps UI resources for menu details, cart review, and checkout. Step four is documenting deployment steps.

This repo is for learning purposes only and is not affiliated with the real assessment.
