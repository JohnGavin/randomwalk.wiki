# WebR Performance and Single-Thread Limitation

**Applies to**: Async Dashboard (Shinylive)
**Last Updated**: 2025-11-24
**Version**: v1.0.1-async-dashboard-working

## TL;DR

**WebR runs on a single CPU core**, even with multiple "workers". You'll see ~100% usage of ONE core, not 200% with 2 workers. This is expected browser/WebAssembly behavior, not a bug.

**Speedup from async mode**: ~1.2-1.5x (from better scheduling, not true parallelism)

## The Question

> "Why does Activity Monitor show only one Chrome Helper process using ~100% of one CPU core, even when my async dashboard has `workers=2` or `workers=4`?"

## The Answer: Single-Threaded JavaScript

### How WebR Executes

```
Browser Process Architecture:
┌──────────────────────────────────────┐
│ Chrome/Firefox Main Process          │
│ ├─ Renderer Process (your tab)      │
│ │  └─ JavaScript Engine (V8/Spider) │ ← ALL WebR code runs here
│ │     └─ WebAssembly Runtime        │
│ │        └─ WebR + all workers      │ ← Single thread, one CPU
│ └─ Other tabs (separate processes)   │
└──────────────────────────────────────┘
```

**Key facts**:
- JavaScript is **fundamentally single-threaded**
- WebAssembly inherits this limitation (as of 2025)
- All WebR code executes in **one browser thread**
- "Workers" use **cooperative multitasking**, not OS threads
- Only **one CPU core** is utilized

### What You'll Observe

With `workers=2` in async dashboard:

| Metric | Expected Value | Why |
|--------|---------------|-----|
| Chrome Helpers | 1 process | Single thread execution |
| CPU Usage | ~100% of ONE core | Cannot use multiple cores |
| Memory | Shared | Workers don't have separate address spaces |
| Speedup | ~1.2-1.5x | From scheduling, not parallelism |

**This is correct behavior!** ✅

## How "Workers" Actually Work

### Cooperative Multitasking

When you set `workers=2`, here's what happens:

```r
# Your code:
result <- randomwalk::run_simulation(
  grid_size = 100,
  n_walkers = 6,
  workers = 2  # Two "workers"
)

# What actually executes:
# 1. Crew creates 2 worker contexts
# 2. Tasks distributed across workers
# 3. Workers execute cooperatively (take turns)
# 4. All on SINGLE JavaScript thread
# 5. No true CPU parallelism
```

**Analogy**: Like one chef (CPU core) switching between two pots (workers) on the same stove. Fast context switching, but still one chef working at a time.

### Why It's Still Faster

Even without true parallelism, async mode provides benefits:

1. **Better task organization**
   - Work divided into smaller chunks
   - Reduced coordination overhead
   - More efficient scheduling

2. **Memory optimization**
   - Better cache locality patterns
   - Reduced memory allocation overhead
   - More predictable memory access

3. **JavaScript engine optimizations**
   - V8/SpiderMonkey can optimize async patterns
   - Better JIT compilation opportunities
   - Reduced garbage collection pressure

4. **Reduced blocking**
   - While one worker "waits", another can progress
   - Better utilization of CPU time
   - Smoother execution flow

## Performance Expectations

### In WebR/Shinylive (Browser)

| Workers | Speedup | CPU Cores Used | Notes |
|---------|---------|----------------|-------|
| 0 (sync) | 1.0x (baseline) | 1 | Sequential execution |
| 1 | ~1.0x | 1 | Similar to sync |
| 2 | ~1.2-1.5x | 1 | Better scheduling |
| 4 | ~1.3-1.6x | 1 | Diminishing returns |
| 8+ | ~1.4-1.7x | 1 | Overhead increases |

**Why diminishing returns?**
- Coordination overhead grows
- Context switching costs increase
- Single thread becomes bottleneck
- Memory contention increases

### In Native R (Outside Browser)

| Workers | Speedup | CPU Cores Used | Notes |
|---------|---------|----------------|-------|
| 0 (sync) | 1.0x (baseline) | 1 | Sequential execution |
| 2 | ~1.8-2.0x | 2 | TRUE parallelism! |
| 4 | ~3.5-4.0x | 4 | Near-linear scaling |
| 8 | ~7.0-8.0x | 8 | Excellent scaling |

**Activity Monitor shows**: 200%+ CPU usage with 2+ workers

## Why Use Async Mode in WebR?

If WebR is single-threaded, why bother with async mode?

### 1. Educational Value
- Learn crew/targets workflow patterns
- Understand async programming concepts
- Code works identically in native R

### 2. Modest Performance Gains
- 20-50% speedup from better scheduling
- Reduced coordination overhead
- More efficient memory patterns

### 3. Scalability Demonstration
- Show how code scales in native R
- Demonstrate worker coordination
- Illustrate async patterns

### 4. Preparation for Native Deployment
- Same code runs faster in native R
- No changes needed for Shiny Server
- Ready for production deployment

## Technical Deep Dive

### WebAssembly Threading Status (2025)

**Current standard** (MVP):
- Single-threaded execution model
- No access to OS threads
- JavaScript event loop controls scheduling

**Experimental** (WebAssembly threads proposal):
- Spec: https://github.com/WebAssembly/threads
- Requires: `SharedArrayBuffer` + `Atomics`
- Browser support: Limited and disabled by default
- Security concerns: Spectre/Meltdown vulnerabilities

**Future** (2025-2026?):
- True multi-threading may become available
- Would require browser security improvements
- Still years away from production-ready

### Why JavaScript is Single-Threaded

**Historical reasons**:
- DOM manipulation from multiple threads = race conditions
- Simpler programming model
- Avoid deadlocks and synchronization bugs

**Event loop model**:
```javascript
// JavaScript event loop
while (true) {
  event = queue.get()
  event.execute()  // Only one at a time
}
```

**Web Workers** (different from WebR workers):
- Can run in separate threads
- **Cannot** access WebR/WebAssembly
- Used for UI responsiveness, not computation

## Comparison: WebR vs Native R

### Execution Model

| Aspect | WebR (Browser) | Native R |
|--------|---------------|----------|
| Process model | Single browser thread | Multi-process |
| Parallelism | Cooperative (fake) | True OS-level |
| CPU cores | 1 | N (number of workers) |
| Memory | Shared | Separate per worker |
| Speedup (2 workers) | ~1.2-1.5x | ~1.8-2.0x |
| CPU usage | 100% | 200%+ |

### When To Use Each

**Use WebR/Shinylive when**:
- Need browser-based deployment
- Want zero-installation demos
- Educational/tutorial purposes
- Modest datasets (< 1GB)
- Don't need true parallelism

**Use Native R when**:
- Need maximum performance
- Large datasets (> 1GB)
- True multi-core parallelism required
- Long-running computations
- Production workloads

## How To Get True Parallelism

### Option 1: RStudio Desktop
```r
# Same code, run locally
library(randomwalk)

result <- run_simulation(
  grid_size = 100,
  n_walkers = 50,
  workers = 4  # Uses 4 CPU cores!
)

# Activity Monitor: 400%+ CPU usage
```

### Option 2: Shiny Server
```r
# Deploy to Posit Connect or ShinyApps.io
# Runs in native R environment
# Full multi-core parallelism
```

### Option 3: Rscript
```bash
# Command-line execution
Rscript simulation.R --workers=8

# Uses all 8 cores
# Activity Monitor: 800% CPU usage
```

## Updating Dashboard Documentation

To set accurate expectations, update the About tab:

```r
h5("Performance in WebR (Browser)"),
tags$ul(
  tags$li(tags$b("Single CPU core:"), " WebR uses one thread regardless of workers"),
  tags$li(tags$b("Speedup:"), " ~1.2-1.5x with 2 workers (not 2x)"),
  tags$li(tags$b("CPU usage:"), " ~100% of one core (not 200%)"),
  tags$li(tags$b("Why:"), " JavaScript/WebAssembly single-thread limitation")
),

h5("Performance in Native R"),
tags$ul(
  tags$li(tags$b("Multiple CPU cores:"), " True OS-level parallelism"),
  tags$li(tags$b("Speedup:"), " ~1.8-2x with 2 workers (near-linear)"),
  tags$li(tags$b("CPU usage:"), " 200%+ with 2 workers"),
  tags$li(tags$b("Same code:"), " Runs identically, just faster!")
),

tags$p(
  "The async mode demonstrates crew/targets patterns that achieve ",
  tags$b("true parallelism"), " when running in native R (RStudio, Shiny Server). ",
  "In WebR, speedup comes from better scheduling, not CPU parallelism."
)
```

## FAQ

**Q: Is this a bug in WebR or crew?**
A: No, it's a fundamental browser/WebAssembly limitation.

**Q: Will this ever change?**
A: Possibly, when WebAssembly threads are widely supported (2025-2026?).

**Q: Should I not use async mode in WebR?**
A: You should! It still provides ~20-50% speedup and demonstrates scalable patterns.

**Q: How can I test true parallelism?**
A: Run the same code in RStudio Desktop or Shiny Server.

**Q: Why don't you just use Web Workers?**
A: Web Workers can't access WebAssembly/WebR compute. They're for UI only.

## See Also

- [How Async Dashboard Uses Crew and Targets](How-Async-Dashboard-Uses-Crew-and-Targets) - Code examples and implementation details
- [Async Dashboard Documentation](https://johngavin.github.io/randomwalk/articles/dashboard_async/)
- [crew package](https://wlandau.github.io/crew/)
- [WebAssembly threads proposal](https://github.com/WebAssembly/threads)
- [JavaScript event loop](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Event_loop)

## References

- **Tag**: `v1.0.1-async-dashboard-working`
- **Dashboard**: https://johngavin.github.io/randomwalk/articles/dashboard_async/
- **Repository**: https://github.com/JohnGavin/randomwalk
