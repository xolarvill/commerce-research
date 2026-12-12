# Commerce Research

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Skills](https://img.shields.io/badge/skills-4-brightgreen.svg)](#skills)
[![GitHub stars](https://img.shields.io/github/stars/xolarvill/commerce-research?style=flat)](https://github.com/xolarvill/commerce-research/stargazers)
[![Works with Claude Code and Codex](https://img.shields.io/badge/works%20with-Claude%20Code%20%2B%20Codex-6b7280.svg)](#install)

Public-evidence research skills for finding and validating product opportunities.

Commerce Research is a set of four skills for Claude Code and Codex. It turns scattered public signals — reviews, marketplaces, competitor pages, communities — into evidence-backed answers about what to sell, to whom, and whether an idea holds up.

No dashboards and no scraped-data dumps. Every skill produces a Markdown report that keeps evidence collection separate from business judgment.

## What makes it different

- Claims stay proportional to what is publicly visible.
- Evidence is collected first; commercial judgment comes after.
- Unclear stays unclear. Each claim gets an explicit confidence level.

## The workflow

Use the skills as a chain when hunting for a product:

1. **Find the pain** — [`find-bad-review`](#find-bad-review) surfaces what customers already hate.
2. **Check the field** — [`analyze-competitor`](#analyze-competitor) shows who sells it and how they position.
3. **Know the buyer** — [`portray-audience`](#portray-audience) maps who buys, why, and what stops them.
4. **Test the candidate** — [`verify-idea`](#verify-idea) pressure-tests the final idea claim by claim.

Each skill also works on its own.

## Install

**Claude Code**

```bash
claude plugin marketplace add xolarvill/commerce-research
claude plugin install commerce-research@commerce-research
```

**Codex**

```bash
codex plugin marketplace add xolarvill/commerce-research --ref main
codex plugin add commerce-research@commerce-research
```

Start a new session afterward so the skills load. In Claude Code they are available as `/commerce-research:<skill>`; in Codex as `$<skill>`.

Prefer plain skill files over a plugin?

```bash
npx skills add xolarvill/commerce-research -a claude-code -a codex -g -y
```

## Skills

### find-bad-review

Research representative public complaints about a product across Amazon, Walmart, Reddit, TikTok, forums, and brand or retailer sites — then turn them into product-weakness and objection themes.

```text
Analyze the public bad reviews for a dog leash across Amazon, Walmart, Reddit, TikTok, forums, and brand sites.
```

### analyze-competitor

Compare a product or brand with public competitors on price ladder, claims, review proof, assortment, and visible positioning.

```text
Compare our dog leash offer against Ruffwear, Max and Neo, and TUG. Focus on price ladder, product claims, review proof, and likely conversion differences.
```

### portray-audience

Infer the audience a product or brand actually attracts: buyer clusters, motivations, objections, and where the fit breaks down.

```text
Analyze this dog leash brand and portray the likely audience clusters, buying motivations, objections, and which audience seems strongest or weakest.
```

### verify-idea

Test a commercial idea claim by claim against current public evidence, with a supported, contradicted, or unclear verdict for each.

```text
Verify the idea of launching a premium retractable dog leash brand on TikTok Shop in the US. Focus on demand, channel fit, competition, CAC/LTV, content fit, logistics, compliance, after-sales drag, source confidence, and brand potential.
```

## Example reports

- [Bad review report](examples/dog-leash-report.md)
- [Competitor report](examples/dog-leash-competitor-report.md)
- [Audience portrait](examples/dog-leash-audience-report.md)
- [Idea verification](examples/premium-retractable-leash-idea-report.md)

## Works well with Obsidian

Reports are Markdown, so research accumulates naturally as linked notes. Open a Claude Code session in an [Obsidian](https://obsidian.md/download) vault and start with:

```plain
/init This is a knowledge vault for Obsidian. I'm researching [topic]. My goal is [goal]. Write all research as Markdown notes, use obsidian-cli to manage them, and follow the skills from github.com/xolarvill/commerce-research.
```

## License

MIT
