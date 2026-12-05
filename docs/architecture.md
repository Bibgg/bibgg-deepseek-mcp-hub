# Architecture & Setup Notes

1. **No Heavy Local Storage on Phone:** Models, chat history, and media stay in cloud/external services (`Cloudflare Workers`, `MongoDB`, `Cloudinary`).
2. **DeepSeek First:** The default model is configured to start immediately on DeepSeek, while new open-source models added to the registry appear automatically in the selector.
3. **Plugins & MCP:** Supports custom MCP endpoints, GitHub/app connectors, and built-in tools (Web search, URL fetch, Document parsing, OCR).
