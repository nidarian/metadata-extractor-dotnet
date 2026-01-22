# Documentation Validation Checklist

**Status:** NOT YET VALIDATED
**Last Updated:** 2026-01-21

## Purpose

These recovered documents are historical artifacts from 2015. The codebase has evolved significantly since then (11 years). Before relying on this documentation, each item should be validated against the current code.

**Do not blindly trust these docs.** They are preserved for reference, not as authoritative guides.

## Critical Questions

Before diving into line-by-line validation, answer these high-level questions:

1. **Is Sharpen still relevant?**
   - Is the project still syncing with the Java version?
   - Or has .NET version diverged and become independently maintained?
   - Check: recent commits, comparison with Java repo

2. **Has the conversion been "completed"?**
   - Are there still Java-isms in the code?
   - Or has it been refactored to idiomatic C#?

3. **What's the upstream Java status?**
   - Is https://github.com/drewnoakes/metadata-extractor still active?
   - Are there features in Java not yet in .NET?

## Validation Tasks

### HowToConvert.md

- [ ] **Sharpen tool** - Is this still the conversion method? Or obsolete?
- [ ] **Java 1.6 requirement** - Has Sharpen been updated for newer Java?
- [ ] **Eclipse Juno requirement** - Still needed or updated?
- [ ] **Sharpen forks referenced** - Do these GitHub repos still exist?
  - [ ] https://github.com/slluis/sharpen
  - [ ] https://github.com/ydanila/sharpen
- [ ] **XMP Core dependency** - Still a dependency? Still needs separate conversion?
- [ ] **NGit Sharpen project** - https://github.com/mono/ngit - still relevant?

### SharpenBugsAndProblems.md

These bugs explain weird patterns in the code. Validate whether:

- [ ] **Iterator→IEnumerator issues** - Are there still Iterator patterns in code?
- [ ] **Generic conversion problems** - Evidence of this in current codebase?
- [ ] **Variable initialization bugs** - Any `bn` style missing initializers?
- [ ] **Signed/unsigned byte** - Is there byte handling code that might be affected?
- [ ] **JUnit→NUnit param order** - Check test files for suspicious patterns
- [ ] **Missing license headers** - Are there files without proper headers?

## Code Archaeology Tasks

Search for evidence of these documented issues:

```bash
# Look for Iterator patterns that might be conversion artifacts
grep -r "Iterator" --include="*.cs" .

# Look for Java-style patterns
grep -r "\.Next()" --include="*.cs" .
grep -r "\.HasNext()" --include="*.cs" .

# Check for byte handling (signed/unsigned issue)
grep -r "sbyte\|SignedByte" --include="*.cs" .
```

## How to Validate

1. Pick an item from the checklist above
2. Search the current codebase for evidence
3. Compare what you find against what the doc claims
4. If accurate: check the box and add a note
5. If outdated: check the box, note what changed

## Validation Log

| Date | Validator | Item | Result | Notes |
|------|-----------|------|--------|-------|
| | | | | |

## Possible Outcomes

After validation, this documentation might be:

1. **Still accurate** - The conversion workflow is still relevant for syncing with Java
2. **Partially outdated** - Some bugs fixed, some patterns remain
3. **Historically interesting only** - Project has diverged, docs explain "why it was weird" but not "how to work with it now"
4. **Completely obsolete** - .NET version is now independently maintained

Any of these outcomes is valuable knowledge. The point is to know which one applies.

## When Validation is Complete

Once all items are checked:
1. Update the Status at the top of this file to "VALIDATED AS OF [date]"
2. Add a summary section describing the current state
3. Note whether Sharpen conversion is still a live workflow or historical artifact
