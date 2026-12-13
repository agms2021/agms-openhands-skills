# AGMS OpenHands Engineering Skills Pack

This repository contains 10 uniquely named Agent Skills:

- `agms-android-profiler` - Android profiling workflow companion
- `agms-play-policy-insights` - Google Play policy pre-submission audit companion
- `agms-full-project-audit`
- `agms-database-migration`
- `agms-web-android-parity`
- `agms-production-debugging`
- `agms-security-audit`
- `agms-api-contract`
- `agms-automated-regression`
- `agms-release-readiness`

## Provenance
The two Android skills are AGMS-authored workflow companions. They are not copied Google-authored skills and are not endorsed by Google. They point users toward upstream Android guidance and official documentation.

## Install in OpenHands
1. Create a GitHub repository named `agms-openhands-skills` under the intended GitHub account.
2. Upload the **contents** of this folder to the repository root, including the hidden `.plugin/` directory and `skills/` directory. Do not upload the outer wrapper directory.
3. In OpenHands > Settings > Skills > Add Repository, enter:
   - Repository: `github:<your-github-username>/agms-openhands-skills`
   - Name: `agms-engineering-skills`
   - Branch: `main`
   - Repository Path: leave blank (manifest is at repository root)
   - Auto-Load: OFF initially
4. Keep built-in Global Skills enabled. The AGMS skill names are unique and do not require disabling built-ins.
5. Refresh/reopen the Skills page and verify the 10 AGMS skills appear before enabling any.

## Safety
These skills are process guidance, not a substitute for tests, security review, legal review, or human approval. They instruct agents not to modify protected AGMS projects, merge PRs, deploy production, or run destructive migrations without authorization.
