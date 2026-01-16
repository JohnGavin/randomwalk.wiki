# randomwalk Wiki

Welcome to the randomwalk package wiki! This wiki contains guides, tutorials, and troubleshooting documentation for developing and deploying the randomwalk R package.

## 📚 Documentation Index

### Development Environment

- **[Troubleshooting FAQ](Troubleshooting-FAQ)** - Quick answers to the most common issues ⚡ **NEW**
- **[Troubleshooting Nix Environment](Troubleshooting-Nix-Environment)** - Solutions for nix environment degradation during long sessions
- **[GitHub Actions and Cachix Optimization](GitHub-Actions-and-Cachix-Optimization)** - Complete guide to caching layers, performance optimization, and troubleshooting ⚡ **NEW**
- **[Working with Claude Across Sessions](Working-with-Claude-Across-Sessions)** - How to preserve context when working with Claude Code
- **[Using Gemini CLI for Large Codebases](Using-Gemini-CLI-for-Large-Codebases)** - Leverage Gemini's large context window for codebase analysis

### Async & Parallel Processing

- **[Async Dashboard Approaches](Async-Dashboard-Approaches)** - Comparison of crew-only vs nanonext broadcasting
- **[Dynamic Grid Broadcasting Algorithm](Dynamic-Grid-Broadcasting-Algorithm)** - Technical deep dive into minimal broadcasting ⭐ **NEW**
- **[How Async Dashboard Uses Crew and Targets](How-Async-Dashboard-Uses-Crew-and-Targets)** - Deep dive into crew patterns and parallel execution
- **[WebR Performance and Single-Thread Limitation](WebR-Performance-and-Single-Thread-Limitation)** - Browser constraints for WebR/Shinylive

### Deployment

- **[Deploying Shinylive Dashboards](Deploying-Shinylive-Dashboards)** - Complete guide to deploying Shinylive dashboards to GitHub Pages, including common issues and solutions

## 🚀 Quick Links

- **Live Dashboard**: [https://johngavin.github.io/randomwalk/articles/dashboard/](https://johngavin.github.io/randomwalk/articles/dashboard/)
- **GitHub Repository**: [https://github.com/JohnGavin/randomwalk](https://github.com/JohnGavin/randomwalk)
- **Package Documentation**: [https://johngavin.github.io/randomwalk/](https://johngavin.github.io/randomwalk/)
- **Latest Release**: [https://github.com/JohnGavin/randomwalk/releases/latest](https://github.com/JohnGavin/randomwalk/releases/latest)

## 🎯 Getting Started

### For New Contributors

1. Read [[Troubleshooting Nix Environment]] to set up your development environment properly
2. Review [[Working with Claude Across Sessions]] to understand the development workflow
3. Check [[Deploying Shinylive Dashboards]] if working on dashboard features

### For Users

- Check out the [live dashboard](https://johngavin.github.io/randomwalk/articles/dashboard/) to try the simulation
- See the [package documentation](https://johngavin.github.io/randomwalk/) for API reference
- Browse the [vignettes](https://johngavin.github.io/randomwalk/articles/) for tutorials

## 📖 About This Wiki

This wiki contains:

- **How-to guides** - Step-by-step instructions for common tasks
- **Troubleshooting** - Solutions to common problems
- **Best practices** - Recommended workflows and patterns
- **Architecture documentation** - Deep dives into technical decisions

## 🤝 Contributing

Found an error or want to improve the documentation?

1. Open an issue on GitHub
2. Submit a PR with documentation improvements
3. Ask questions in GitHub Discussions

## 📝 Wiki Structure

```
Home (you are here)
├── Development Environment
│   ├── Troubleshooting FAQ
│   ├── Troubleshooting Nix Environment
│   ├── GitHub Actions and Cachix Optimization
│   ├── Working with Claude Across Sessions
│   └── Using Gemini CLI for Large Codebases
├── Async & Parallel Processing
│   ├── Async Dashboard Approaches
│   ├── Dynamic Grid Broadcasting Algorithm ⭐ NEW
│   ├── How Async Dashboard Uses Crew and Targets
│   └── WebR Performance and Single-Thread Limitation
└── Deployment
    └── Deploying Shinylive Dashboards
```

## 🔗 External Resources

- **R Package Development**: [R Packages (2e)](https://r-pkgs.org/)
- **Nix & R**: [rix package](https://docs.ropensci.org/rix/)
- **Shinylive**: [Shinylive for R](https://posit-dev.github.io/r-shinylive/)
- **Targets**: [targets package](https://docs.ropensci.org/targets/)

---

**Last updated**: December 2024
**Maintainer**: John Gavin
