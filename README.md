# fabric-iq-agent

A **LangGraph** agent grounded in governed Fabric data: a **Fabric IQ ontology** over an
energy lakehouse Gold layer, exposed through the open-source **Fabric Local MCP**
server, with a BYO-LLM fallback chain and a measured golden-set evaluation — accuracy
numbers, not vibes.

**Status: 🚧 in development** — the outline below is the plan; this README grows with
the build.

## Planned build

- Fabric IQ ontology over the Gold star schema of
  [fabric-energy-lakehouse](https://github.com/gonzalonao/fabric-energy-lakehouse).
- Fabric Local MCP server as the tool surface; LangGraph agent on top.
- BYO-LLM fallback chain (OpenRouter → Groq).
- Evaluation: a small golden question set with measured answer accuracy.

## License

[MIT](LICENSE)
