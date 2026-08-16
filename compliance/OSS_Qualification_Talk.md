# OSS Qualification

## Context

Embedded Linux automotive software with 150+ OSS packages, requiring 10+ years of security maintenance with minimal changes during the maintenance phase.

## Activities

### License Compliance Check

- License must not be blacklisted
- License terms must be applicable to the project
- Special attention to copyleft and permissive licenses

### Health Check

Evaluate each OSS component for:

- update frequency, 
- support community, 
- popularity, 
- documentation and testing, 
- problem resolution, 
- compiler warnings

### Static Code Analysis

- OSS has no common coding standards (unlike closed-source MISRA etc.)
- Use a small, security-focused ruleset rather than closed-source rules

### Open-Source Tests

- Run OSS unit tests to verify project-specific configuration

### CVE Monitoring

- Monitor all OSS components for CVEs across the full product lifecycle
- Requires a defined strategy for handling and mitigating CVEs

### Fuzz Testing

- Automated black-box testing of external interfaces
- Identifies security and robustness issues

## Activity Timeline

Activities are applied at each phase:

- **Integration**: License check → Health check → Static code analysis → OSS tests
- **Ongoing** (parallel): Fuzz testing + CVE monitoring
- **Each release**: License check → Health check → Static code analysis → OSS tests

## Lessons Learned

| Activity             | Key Lessons                                                                                                                                                |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Health check         | No common standards makes comparison difficult; subjective, but finding even one untrusted component justifies the effort                                  |
| Static code analysis | Closed-source rulesets produce >250k noisy findings; a small security-focused ruleset yields valid, actionable results (e.g. missing init, use-after-free) |
| Open-source tests    | Good for regression testing; not sufficient to qualify software for project use; QEMU runs produce many false positives                                    |
| CVE monitoring       | Commercial tools don't fit long-lifetime automotive needs; updates may cause performance issues; separate project-specific patches to ease maintenance     |
| Fuzz testing         | High initial setup effort (especially kernel via syzkaller); produced relevant findings even in the Linux kernel                                           |

## Summary

To avoid field failures, trust OSS components, and apply them reliably:

- **Health check** — increase trust in components
- **Static code analysis + fuzz testing** — produce more robust software
- **Open-source tests** — prevent regressions from patches and configuration changes
- **CVE monitoring** — keep software secure over its full lifetime

## Quellen

> Source: *Experiences with responsible usage of Open-Source Software* — Elektrobit, July 2023  
> 
> Authors: Susanne Hartkopf, Thomas Irgang, Jozef Komenda, Alexander Much
