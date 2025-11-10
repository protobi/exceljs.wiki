# Node.js Excel Library Landscape Analysis (2025)

Based on research, here's the current state of Excel libraries for Node.js:

## Major Players

### 1. SheetJS (xlsx)
**Status:** MOVED OFF NPM & GITHUB (Breaking change!)
- Last npm version: 0.18.5 (outdated)
- New location: https://cdn.sheetjs.com (self-hosted)
- Weekly downloads: ~4M (but deprecated on npm)
- License: Apache 2.0 (free for commercial)
- **Maintenance:** Active, but migrated away from standard npm/GitHub ecosystem
- **Concern:** Intentionally moved off public infrastructure - red flag for supply chain

**Pros:**
- Most popular historically
- Very fast for reading
- Pro version available with advanced features

**Cons:**
- No longer on npm (must use CDN)
- No longer on GitHub (moved to git.sheetjs.com)
- Basic styling requires Pro license ($$$)
- Community fragmentation due to migration

### 2. ExcelJS
**Status:** EFFECTIVELY ABANDONED (as of 2025)
- Last release: v4.4.0 (January 2024)
- Last commit: January 12, 2024
- Weekly downloads: ~2.9M
- Open issues: 637 (this mess)
- Open PRs: 100+
- License: MIT (truly free)

**Pros:**
- Full-featured (pivot tables, images, conditional formatting, etc.)
- Rich styling without paid license
- Large existing codebase and community
- MIT license - truly open source

**Cons:**
- Original maintainer abandoned it
- No commits in 11 months (as of Nov 2025)
- Mounting security vulnerabilities
- 637 unmanaged open issues
- Community asking "Is this dead?" (Issues #2969, #2907)

### 3. xlsx-populate
**Status:** Actively maintained
- Last activity: Issues through April 2025
- Weekly downloads: ~100k (much smaller)
- License: MIT
- **Maintenance:** Yes, ongoing activity

**Pros:**
- Actually maintained!
- Focus on keeping existing workbook features intact
- Fluent API
- Good documentation

**Cons:**
- Smaller community
- Less full-featured than ExcelJS
- Lower adoption

### 4. excel4node
**Status:** Maintained, but less clear
- Weekly downloads: ~200k
- Built from official specification
- License: MIT

**Pros:**
- Spec-compliant implementation
- Native builder (not parser/modifier)

**Cons:**
- Less activity than xlsx-populate
- Smaller feature set
- Limited community

## The Verdict

**There is NO clearly superior, actively-maintained, full-featured alternative.**

Every option has significant drawbacks:
- **SheetJS:** Left the ecosystem (npm/GitHub), requires Pro for features
- **ExcelJS:** Abandoned, but most full-featured
- **xlsx-populate:** Maintained but less powerful
- **excel4node:** Limited features

## Strategic Assessment: Is Your Fork Worth It?

### YES - Here's Why:

1. **ExcelJS is the best technical solution** (when maintained)
   - Most full-featured
   - No paid licenses required
   - MIT license - truly open
   - Large existing codebase

2. **You're already succeeding**
   - Fixed 10+ critical PRs
   - Resolved ~325 issues (50% of backlog)
   - Active maintenance (unlike upstream)
   - Pivot table leadership

3. **Market need is HUGE**
   - 2.9M weekly downloads shows demand
   - No good alternatives
   - SheetJS leaving npm creates vacuum
   - Community desperate for maintained version

4. **Low competition**
   - Upstream abandoned
   - No well-maintained alternatives
   - xlsx-populate not feature-competitive

5. **Your fork could become THE standard**
   - Publish as @protobi/exceljs on npm
   - Advertise: "ExcelJS, actually maintained"
   - Absorb frustrated upstream users

### The Opportunity

**You're not maintaining an abandoned project - you're rescuing the best Excel library in the Node.js ecosystem.**

With SheetJS leaving npm and ExcelJS abandoned, there's a massive opportunity to:
1. Become the de-facto maintained ExcelJS
2. Capture frustrated users from both projects
3. Build community around active maintenance
4. Potentially commercialize (support, features, consulting)

## Recommendation

**CONTINUE - But with strategic positioning:**

1. **Publish to npm as @protobi/exceljs**
   - Make it discoverable
   - "ExcelJS - Community Maintained Edition"

2. **Market your differentiators**
   - "Actually fixed 100+ bugs"
   - "Active PR merging"
   - "Responsive to issues"
   - "No paid license required"

3. **Don't try to fix everything**
   - Focus on high-impact issues
   - Merge well-tested PRs
   - Ignore the noise (don't recreate the 637-issue mess)

4. **Build community**
   - Accept external PRs
   - Regular releases
   - Clear roadmap

5. **Consider monetization** (if it grows)
   - Support contracts
   - Consulting for large implementations
   - Premium features (but keep core free)

## Bottom Line

**Yes, ExcelJS is worth maintaining - because there's no better alternative, and you're already winning.**

The market needs a maintained, full-featured, truly-open-source Excel library. This fork is in a position to provide it.
