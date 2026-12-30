
# SQL Obfuscator

*Your schema is none of our business.*

Offline browser-based SQL obfuscation and restoration tool

SQL Obfuscator replaces names in SQL and PL/SQL with random six-letter aliases. You can share a simplified example with a colleague or an AI assistant, then restore the original names in their reply while keeping their edits.

Everything runs locally in a single HTML file. The tool makes no network requests and never executes your SQL.

## Release policy

The first draft turned out to be perfect, so we consider it highly unlikely that a second release will ever be necessary.

If you happen to find a bug, please open an issue with a small, fictional SQL example. Thank you in advance for your discretion. We would hate for the version number to get out of hand.

## Quick start

Download `sql_obfuscator.html` and open it in a modern browser. No installation, server or internet connection is required once you have the file.

The interface is in Finnish. Click **Kokeile esimerkkiä** (Try an example) to see all four panels in action, then **Tyhjennä kaikki** (Clear all) to start your own session.

| Step | Panel | What to do |
| --- | --- | --- |
| 1 | Alkuperäinen SQL | Paste your original SQL and click **Obfuskoi**. |
| 2 | Obfuskoitu SQL | Review the output. Click **Kopioi** to copy it. |
| 3 | Obfuskoitu AI-palaute | Paste the edited reply and click **Palauta**. |
| 4 | Palautettu SQL | Check the restored names and review the changes before running anything. |

Use **Ctrl + Enter** or **Cmd + Enter** in either input panel to run its action.

**Keep the tab open.** The name mapping lives only in that tab’s memory. You can process several related scripts with the same mapping. Reloading or closing the page, or clicking **Tyhjennä kaikki**, discards it. Clearing the page leaves your clipboard untouched.

## Example

Suppose you want a second opinion on this Oracle statement.

```sql
ALTER TABLE kirjasto.lainat
  ENABLE CONSTRAINT lainat_fk;
```

You share the obfuscated version. The aliases will vary each session.

```sql
ALTER TABLE jxrlri.aqulsf
  ENABLE CONSTRAINT zcdqqp;
```

Your reviewer adds `NOVALIDATE`. Paste their reply into the lower-left panel and click **Palauta**. The resulting change is easy to review.

```diff
 ALTER TABLE kirjasto.lainat
-  ENABLE CONSTRAINT lainat_fk;
+  ENABLE NOVALIDATE CONSTRAINT lainat_fk;
```

## What to check before sharing

The tool matches words, including those in comments and string literals. It skips words on its SQL keyword lists, even when they happen to be object names. Numbers, SQL structure and other identifying details can remain visible. Remove secrets and sensitive values yourself, and follow your organisation’s rules for sharing code.

- Identical spellings reuse the same alias. Different spellings such as `lainat` and `LAINAT` can receive different aliases.
- Restoration matches whole aliases, even if a reviewer changed their letter case. New names introduced in a reply generally stay as written.
- The automatic round-trip check verifies that the tool can reconstruct the text you pasted. It cannot verify confidentiality or the correctness of a proposed SQL change.

## License

Copyright © 2026 Mikko Suominen. Released under the MIT License. The full license travels with the HTML file and is available under **MIT-lisenssi** in the footer.

---

*Trust is good. `diff` is better.*
