# randomwalk Wiki

Random walk simulation package for R with vectorized browser dashboard and optional parallel processing via crew.

## Project-Specific Documentation

### Simulation Execution

- **[Async Dashboard Approaches](Async-Dashboard-Approaches)** - All execution modes: vectorized WebR, sync, crew async, chunked, and deprecated broadcasting
- **[Dynamic Grid Broadcasting Algorithm](Dynamic-Grid-Broadcasting-Algorithm)** - Historical reference: nanonext pub/sub algorithm (DEPRECATED)
- **[How Async Dashboard Uses Crew and Targets](How-Async-Dashboard-Uses-Crew-and-Targets)** - Crew patterns for native R parallel execution

### Architecture (April 2026)

The browser dashboard (`dashboard_comprehensive.qmd`) uses a **vectorized inline engine**:
- All walkers move simultaneously via matrix operations (10-50x faster than per-walker loops)
- Non-blocking execution via JS round-trip batching (`sendCustomMessage` → `setTimeout` → `setInputValue`)
- No dependency on the `randomwalk` package at runtime (inline fallback functions)
- `invalidateLater()` does NOT yield WebR's Web Worker thread — only JS round-trips work
- Dark mode toggle, quintile statistics with launch/termination grouping

## General Documentation

For generic R package development, Nix environment, deployment, and troubleshooting:

**See the [llm wiki](https://github.com/JohnGavin/llm/wiki)** which contains:

| Topic | llm Wiki Page |
|-------|---------------|
| Nix environment setup & GC roots | [Nix Environment Guide](https://github.com/JohnGavin/llm/wiki/Nix-Environment-Guide) |
| Troubleshooting & diagnostics | [Technical Notes](https://github.com/JohnGavin/llm/wiki/Technical-Notes) |
| Shinylive/WebR deployment | [Shinylive Lessons Learned](https://github.com/JohnGavin/llm/wiki/Shinylive-Lessons-Learned) |
| WebR/WASM build workflows | [R-WASM Build Workflows](https://github.com/JohnGavin/llm/wiki/R-WASM-Build-Workflows) |
| pkgdown + GitHub Pages | [Deployment Strategy](https://github.com/JohnGavin/llm/wiki/Deployment-Strategy-Pkgdown-GitHub-Pages) |

## Quick Links

- **Live Dashboard**: https://johngavin.github.io/randomwalk/articles/dashboard_comprehensive.html
- **GitHub Repository**: https://github.com/JohnGavin/randomwalk
- **Package Documentation**: https://johngavin.github.io/randomwalk/

## External Resources

- **Shinylive**: [Shinylive for R](https://posit-dev.github.io/r-shinylive/)
- **Crew**: [crew package](https://wlandau.github.io/crew/)
- **Targets**: [targets package](https://docs.ropensci.org/targets/)

---

**Last updated**: April 2026
**Maintainer**: John Gavin
