### Hi, I'm Hardik

I make AI agents reliable enough to trust with real work, and I build software for field-service teams: technicians, dispatch, and work orders.

**Building now (Dec 2026)**
- **toolchaos**: chaos engineering for agent tool calls. Record an MCP session, replay it deterministically, inject 429s, timeouts and schema drift, and measure pass^k across models. *(public soon)*
- **dispatch-repair-bench**: an open benchmark for same-day schedule repair in field service. It compares a solver, an LLM, and a hybrid where the LLM only reads the messy notes. *(public soon)*

**Shipped**
- [meeras-cozy-kitchen-v2](https://github.com/Hardik-S/meeras-cozy-kitchen-v2): the ordering and quote site for a real small business. It has 190+ commits, tests, idempotent data migrations, and is [live](https://v2-bice-xi.vercel.app).
- [scopeguard](https://github.com/Hardik-S/scopeguard): freezes a coding agent's file scope and returns a PASS, FAIL or INCOMPLETE receipt from the actual Git diff plus required checks.
- [tool-schema-replay](https://github.com/Hardik-S/tool-schema-replay): catches MCP tool-schema changes that break recorded agent calls.
- [sheetguard](https://github.com/Hardik-S/sheetguard): checks a saved `.xlsx` against a JSON contract without opening Excel or recalculating formulas.

**Stack:** TypeScript, Python, Salesforce, OR-Tools, MCP, Vercel.
