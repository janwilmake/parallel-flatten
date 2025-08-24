The `getFlatResult` function is a utility designed to transform complex task results with nested basis information into flat, single-level objects that are much easier to work with in automation platforms like n8n, Zapier, Make (formerly Integromat), or similar no-code/low-code tools.

**Key Benefits:**

- **Platform Compatibility**: Many automation platforms struggle with nested objects but excel at handling flat key-value structures
- **Immediate Access**: Confidence levels and evidence are placed right next to their corresponding data fields
- **Rich Evidence**: Each field gets comprehensive markdown-formatted evidence including reasoning, confidence indicators with emojis, and clickable source citations
- **Smart Citations**: Uses scroll-to-text URL fragments to link directly to relevant excerpts in source documents

**Use Cases:**

- Integrating AI-generated research results into workflow automation
- Creating dashboards that need to display both data and its reliability
- Building systems where users need quick access to source validation
- Converting complex AI outputs into formats suitable for spreadsheets or databases

The function maintains type safety through TypeScript generics while ensuring the output structure is predictable and automation-friendly.
