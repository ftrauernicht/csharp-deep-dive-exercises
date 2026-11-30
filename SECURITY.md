🇬🇧 English | 🇩🇪 [Deutsch](SECURITY.de.md)

# Security

## Reporting a vulnerability

Please **not as a public issue.** Use GitHub's private report instead:
*Security → Report a vulnerability*. The feature is enabled on this
repository, and what you write there is visible only to me.

This is a set of exercises, not a product with an on-call rota. A reply may
take a few days. You get a thank you regardless.

## Which states are maintained

Only `main` and the most recent release.

## Attack surface

Very small. What you end up with here is a class library and its tests — no
service, no network, no authentication, no data. The exercises are about
`Equals` and `GetHashCode`, a dictionary you build yourself, and deferred
execution in LINQ. None of it takes input from outside.

Two things remain:

- **What the exercises teach.** If an exercise or the sample solution presents
  an unsafe practice as the right one, that is a real report. Working through a
  set of exercises means adopting its habits.
- **The supply chain.** The tests pull xUnit and its dependencies. Dependabot
  keeps them current and the security alerts are switched on.

An exercise that deliberately contains a bug for you to find is **not** a
vulnerability — that is the assignment.

## What is already in place

| Measure | Where |
|---|---|
| Build, tests, links and bilingual file pairs on every pull request | `.github/workflows/ci.yml` |
| Dependabot weekly, security alerts, private reporting | `.github/dependabot.yml`, repository settings |
