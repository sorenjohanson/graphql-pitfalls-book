# GraphQL security pitfalls for bBeginners
![GraphQL](https://img.shields.io/badge/GraphQL-Security-blueviolet?style=flat&logo=graphql&logoColor=white) [![CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)

**Hands-on GraphQL security guide exposing cache pitfalls, introspection leaks, broken auth, and resolver vulnerabilities.** Beginner-focused with vulnerable/secure code examples.

## Quick start

```bash
git clone git@github.com:sorenjohanson/graphql-pitfalls-book.git
cd graphql-pitfalls-book
mdbook serve # http://localhost:3000
```

**Build formats:**

`mdbook build` - static HTML
`mdbook test` - Test that code samples compile


## Table of contents
| Chapter | Vulnerability | Key Pitfall |
|---------|---------------|-------------|
| 1 | [Introspection leakage](src/introspection_leakage.md) | `__schema` dumps full API |
| 2 | [Broken authorisation](src/broken_auth.md) | IDOR on private objects |
| 3 | [Caching pitfalls](src/caching_pitfalls.md) | Object ID normalisation DoS |
| 4 | [Excessive query depth](src/excessive_query_depth.md) | Nested exhaustion attacks |

## Style guide

This book uses British English throughout. It also follows the FT house style guidelines:

- Watch out for hyphens. 60-year-olds is not the same 60 year olds, or 60-year olds
- Numbers one to nine are written out, after that everything is figures
- Percentages are figures no matter what, so 1 per cent, 2 per cent etc
- Per cent is written as per cent, except in headlines, graph labels or bullet points, where it's %
- Million is abbreviated to mn, billion to bn
- Dates: August 16 2017 (no commas)
- Job titles do not have capitals
- Don't use capitals when describing things, however important they might seem, so no Bond Market, for example
- Acronyms, which can be pronounced as a word, should be in sentence case (eg Acas), and initialisms, which cannot be pronounced, should be all in capitals (eg DWP)
- Make sure you put figures in full when referring to a range. Use £5bn-£10bn, rather than £5-£10bn, which is very different

(This will be adjusted to be more tech-focused as the book progresses)