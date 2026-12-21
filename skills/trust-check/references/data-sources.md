# Free public data sources

All sources below are free, need no account and return structured data. Addresses are not listed here: find each source's current official data interface or page by web search, then query it as described. Respect rate limits; if a request fails, mark the source "not available" and continue.

Some Claude apps refuse addresses that were not shown in the conversation or found by search. Each source therefore also has a human-readable page that web search can find; see the fallback steps in the trust-check skill.

## OpenSSF Scorecard

- Query: the Scorecard results for the GitHub repository (owner and name), from the Scorecard data interface or its public viewer.
- Use: `score` (0–10) and checks. Most relevant checks: `Maintained`, `Code-Review`, `Branch-Protection`, `Dangerous-Workflow`, `Pinned-Dependencies`, `Signed-Releases`, `Vulnerabilities`, `Security-Policy`, `License`, `Binary-Artifacts`.
- Coverage: repositories in the weekly scan or that publish their results. Missing repository = "not available", not a failure.
- Data licence: CDLA Permissive 2.0.

## Open Source Insights

- Query: the package (ecosystem and name: JavaScript, Python, Go, Maven, Cargo, NuGet), then the version that would be used, then each advisory by id. Percent-encode scoped names.
- Use: licences, advisory keys, links, publish dates; advisory details come from OSV.
- Use the default version unless the user's configuration pins another.

## GitHub repository metadata

- Query: the repository (owner and name) through GitHub's public data interface or its page.
- Use: owner type, creation date, last push, archived flag, stars, open issues, licence, default branch.
- The limit without sign-in is low (about 60 requests per hour); use sparingly.

## Package registries

- JavaScript registry entry for the package: maintainers, release history, lifecycle scripts that run on setup, repository link.
- Python Package Index entry for the package: author, project links, licence, releases.

## Official MCP Registry

- Query: search servers by name (latest versions), then the server's latest version record.
- Use: repository, packages, remote endpoints, version, and registry metadata (status, published dates). A reverse-DNS namespace (a GitHub user namespace or an owned domain) indicates verified publisher ownership.
- If the interface has changed, find the current one in the Model Context Protocol documentation.

## OWASP references (for mapping risks)

- OWASP Top 10 for LLM Applications
- OWASP Top 10 for MCP (verify the current version and item names by web search)
