<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
# SITE-02: 3 broken links: the site links to addresses that answer an error

Filed from the crawl of 2026-12-17, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** A visitor who follows one of these links reaches an error instead of the page promised.

**Likely fix:** Point each link at a page that exists, or bring the page back (or redirect its old address to where it went).

**Where:**

- https://www.loancrate.com/mortgage-tech-debt-crisis: answered 404; linked from /blog/post-closing-automation/
- https://www.loancrate.com/the-case-for-progressive-automation: answered 404; linked from /blog/post-closing-automation/
- https://www.loancrate.com/auto-qc-loancrate: answered 404; linked from /blog/post-closing-automation/

## Items expected open

- `SITE-02-0c33f116` /mortgage-tech-debt-crisis: answers 404 (linked from /blog/post-closing-automation/) (since 2026-12-17)
- `SITE-02-93f701f5` /the-case-for-progressive-automation: answers 404 (linked from /blog/post-closing-automation/) (since 2026-12-17)
- `SITE-02-e58e37b1` /auto-qc-loancrate: answers 404 (linked from /blog/post-closing-automation/) (since 2026-12-17)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
