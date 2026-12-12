### Hi, I'm Hardik

I make AI agents reliable enough to trust with real work, and I build software for field-service teams: technicians, dispatch, and work orders.

**Building now (Dec 2026)**
- [faultline](https://github.com/Hardik-S/faultline): a Raft-replicated key-value store on its own LSM storage engine, tested by deterministic simulation. One seed drives every network, disk and clock fault, so any failing run replays exactly, and a linearizability checker verifies every history. In Rust.
- **leasecache**: the lease and invalidation design from *Scaling Memcache at Facebook* (NSDI '13), built on faultline, with a hot-key herd experiment. *(coming)*

**Shipped**
- [meeras-cozy-kitchen-v2](https://github.com/Hardik-S/meeras-cozy-kitchen-v2): the ordering and quote site for a real small business. It has 190+ commits, tests, idempotent data migrations, and is [live](https://v2-bice-xi.vercel.app).
- [scopeguard](https://github.com/Hardik-S/scopeguard): freezes a coding agent's file scope and returns a PASS, FAIL or INCOMPLETE receipt from the actual Git diff plus required checks.
- [tool-schema-replay](https://github.com/Hardik-S/tool-schema-replay): catches MCP tool-schema changes that break recorded agent calls.
- [sheetguard](https://github.com/Hardik-S/sheetguard): checks a saved `.xlsx` against a JSON contract without opening Excel or recalculating formulas.

**Stack:** Rust, TypeScript, Python, Salesforce, OR-Tools, MCP, Vercel.
