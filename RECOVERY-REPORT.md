# Documentation Recovery Report

**Date:** 2026-01-21
**Recovered by:** Jay + Claude (nidarian fork)
**Branch:** `docs-archive`

## Summary

This branch preserves documentation that was deleted from the upstream repository. These files contain critical institutional knowledge about how this project was created - specifically, how it was converted from Java to C# using the Sharpen tool.

This is the project's **origin story** - without it, future maintainers have no idea why certain code patterns exist or how to work with the upstream Java version.

## What Was Deleted

| File | Lines | Content |
|------|-------|---------|
| `HowToConvert.md` | 43 | Complete guide to Java→C# conversion using Sharpen |
| `SharpenBugsAndProblems.md` | 36 | Known bugs in Sharpen and their workarounds |

**Total: 79 lines of irreplaceable conversion knowledge**

Also deleted in the same commit (not recovered here):
- `convert.sh` (110 lines) - Conversion shell script
- `sharpen-all-options` (284 lines) - Sharpen configuration
- `doc/Com.Drew.Doxyfile` (2401 lines) - Doxygen config
- `appveyor.yml` (51 lines) - Old CI config

**Total commit deletion: 2,936 lines**

## When and Why It Was Deleted

**Commit:** `b0e6f02b8454f2c7c392d1c23a693d306f1c6a06`
**Date:** June 21, 2015
**Author:** Drew Noakes (git@drewnoakes.com)
**Message:** "Remove unused files."

## Why This Matters

### The "Unused Files" Fallacy

These files were labeled "unused" but they contain:

1. **Tool compatibility requirements** that took trial and error to discover:
   - Java 1.6 specifically (newer versions break Sharpen)
   - Eclipse Juno 2012 specifically (newer versions break Sharpen)
   - Links to compatible Sharpen forks

2. **The conversion workflow** - how to actually use Sharpen:
   - Project setup in Eclipse
   - Configuration file locations
   - Dependency conversion order (XMP Core must be converted first)
   - Where to find the output

3. **Known bugs and workarounds** (from SharpenBugsAndProblems.md):
   - Iterator conversion issues
   - Generic type handling problems
   - Variable initialization getting silently dropped
   - Java signed byte vs C# unsigned byte differences
   - JUnit → NUnit parameter order differences
   - License header comments getting stripped

### Why the Code Looks the Way It Does

Without this documentation, a future maintainer looking at the codebase might wonder:
- Why are there weird patterns that look like translated Java?
- Why do some constructs seem unnecessarily verbose?
- How do I sync changes from the upstream Java metadata-extractor?

**The answer is in these deleted files.** The code was auto-converted with a buggy tool, and these docs explain the bugs.

## Key Knowledge Preserved

### From HowToConvert.md

> "Sharpen doesn't gives from the box result which could be used immediately. Converting is iterative process where with each step you can find new parts of code which could be replaced with native .Net calls or your own wrappers. This can take long time."

This explains the hybrid Java/.NET style visible throughout the codebase.

### From SharpenBugsAndProblems.md

> "java byte is signed. c# byte unsigned. But by default byte replaced by byte."

This is a subtle bug that could cause data corruption in image parsing code. Without this note, a maintainer might not know to look for it.

> "loses file header comments (for example with license text)"

This explains why license headers might be missing from some files - it's a Sharpen bug, not intentional removal.

## Investigation Details

This recovery was triggered by an investigation into upstream maintenance patterns. The concern: when maintainers "clean up" documentation, they sometimes remove institutional knowledge that isn't fully captured elsewhere.

### Commands Used to Investigate

```bash
# Find commits with large deletions in docs
git log --all --numstat --oneline -- "*.md" | awk '...'

# Find the deletion commit
git log --all --oneline --diff-filter=D -- "HowToConvert.md"

# View deleted content
git show b0e6f02b^:HowToConvert.md
```

## Preservation Strategy

This `docs-archive` branch:
1. Restores the 2 critical markdown files
2. Contains this report for future reference
3. Should NOT be merged to main - it exists for reference only
4. Can be consulted when trying to understand the codebase's Java origins

## Fork Remotes (Correctly Configured)

| Remote | URL | Purpose |
|--------|-----|---------|
| origin | https://github.com/nidarian/metadata-extractor-dotnet.git | Jay's fork |
| upstream | https://github.com/drewnoakes/metadata-extractor-dotnet.git | Original |
| gitea | https://git.itcraft-support.com/ClaudeCode/metadata-extractor-dotnet.git | Backup |

## Related: Upstream Java Project

The original Java version of this library:
- https://github.com/drewnoakes/metadata-extractor

If future work requires syncing with Java changes, these recovered documents explain how the original conversion was done.
