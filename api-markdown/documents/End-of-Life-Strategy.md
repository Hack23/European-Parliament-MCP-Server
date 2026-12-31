[**European Parliament MCP Server API v1.4.78**](../README.md)

***

[European Parliament MCP Server API](../modules.md) / End-of-Life-Strategy

<p align="center">
  <img src="https://hack23.com/icon-192.png" alt="Hack23 Logo" width="192" height="192">
</p>

<h1 align="center">📦 European Parliament MCP Server — End-of-Life Strategy</h1>

<p align="center">
  <strong>🛡️ Proactive Technology Lifecycle Management for MCP Server</strong><br>
  <em>📦 Current Stack Maintenance • 🔄 Node.js New Release Model • ⚡ Future-Ready Architecture</em>
</p>

<p align="center">
  <a href="#"><img src="https://img.shields.io/badge/Owner-CEO-0A66C2?style=for-the-badge" alt="Owner"/></a>
  <a href="#"><img src="https://img.shields.io/badge/Version-3.5-555?style=for-the-badge" alt="Version"/></a>
  <a href="#"><img src="https://img.shields.io/badge/Effective-2026--03--12-success?style=for-the-badge" alt="Effective Date"/></a>
  <a href="#"><img src="https://img.shields.io/badge/Review-Annual-orange?style=for-the-badge" alt="Review Cycle"/></a>
</p>

**📋 Document Owner:** CEO | **📄 Version:** 3.5 | **📅 Last Updated:** 2026-12-31 (UTC)
**🔄 Review Cycle:** Annual | **⏰ Next Review:** 2027-04-21  
**🏷️ Classification:** Public (Open Source MCP Server)

---

## 📑 Table of Contents

- [EOL Strategy Overview](#-eol-strategy-overview)
- [Current Technology Stack](#-current-technology-stack-analysis)
- [Technology Lifecycle Matrix](#-technology-lifecycle-matrix)
- [Node.js Release Schedule Evolution](#-nodejs-release-schedule-evolution)
- [Node.js Version Strategy](#-nodejs-version-strategy)
- [Node.js Transition Roadmap](#-nodejs-transition-roadmap)
- [Dependency EOL Monitoring](#-dependency-eol-monitoring)
- [npm Package Lifecycle](#-npm-package-lifecycle)
- [EOL Trigger Criteria](#-eol-trigger-criteria)
- [Migration Procedures](#-migration-procedures)
- [Archive & Preservation](#-archive--preservation)
- [Policy Alignment](#-policy-alignment)
- [Related Documents](#-related-documents)
- [Revision History](#-revision-history)

---

## 🎯 EOL Strategy Overview

### **📋 Strategic Objective**

The European Parliament MCP Server will maintain its current technology stack, using Node.js `>=26.0.0`, npm `>=10.0.0`, TypeScript 7.1.2 as its primary compiler, and TypeScript 6.0.3 for compatibility. Dependency versions are tracked in `package.json` and maintained with comprehensive automated testing and security validation, following Hack23 AB's **"Living on the Edge"** philosophy.

This strategy aligns with [Hack23 AB's Vulnerability Management Policy](https://github.com/Hack23/ISMS-PUBLIC/blob/main/Vulnerability_Management.md).

### **🏷️ Business Impact Classification**

| Dimension | Level | EOL Impact | Rationale |
|----------|-------|------------|-----------|
| **🔐 Confidentiality** | [![Public](https://img.shields.io/badge/C-Public-lightgrey?style=flat-square)](https://github.com/Hack23/ISMS-PUBLIC/blob/main/CLASSIFICATION.md#confidentiality-levels) | Low | Open source, public data |
| **🔒 Integrity** | [![Moderate](https://img.shields.io/badge/I-Moderate-yellow?style=flat-square)](https://github.com/Hack23/ISMS-PUBLIC/blob/main/CLASSIFICATION.md#integrity-levels) | Medium | Data accuracy matters |
| **⚡ Availability** | [![Standard](https://img.shields.io/badge/A-Standard-lightgreen?style=flat-square)](https://github.com/Hack23/ISMS-PUBLIC/blob/main/CLASSIFICATION.md#availability-levels) | Medium | Tolerates maintenance windows |

---

## 📦 Current Technology Stack Analysis

```mermaid
graph TB
    subgraph "🏗️ Core Runtime"
        NODE[Node.js >=26.0.0]
        NPM[npm >=10.0.0]
        TS[TypeScript 7.1.2 primary]
        TS6[TypeScript 6.0.3 compatibility]
    end
    subgraph "📦 Key Dependencies"
        MCP["@modelcontextprotocol/sdk 1.32.3"]
        ZOD[Zod 4.6.7]
        UND[undici 8.14.1]
        LRU[lru-cache 11.6.8]
    end
    subgraph "🧪 Testing"
        VIT[Vitest 5.1.2]
    end
    subgraph "🔧 Build & Distribution"
        GHA[GitHub Actions]
        TSC[TypeScript 7.1.2 compiler]
    end

    NODE --> TS --> MCP & ZOD & UND & LRU
    NODE --> NPM
    TS --> TSC
    VIT --> GHA
```

---

## 🔄 Technology Lifecycle Matrix

| Component | Current Version | EOL Date | Risk Level | Migration Path |
|-----------|----------------|----------|------------|---------------|
| **Node.js** | >=26.0.0 (package engine requirement) | April 2029 | 🟢 Low | Node.js 26 is the current production baseline and entered LTS in October 2026; evaluate later releases through the CI strategy. |
| **Node.js 27** | Releasing April 2027 (nightly testing) | April 2030 | 🟢 Low | New annual release model; every release becomes LTS. Nightly builds tested in CI. |
| **TypeScript compiler** | 7.1.2 (`typescript-7` npm alias) | Active | 🟢 Low | Primary compiler used by build and type-check scripts; follow supported releases. |
| **TypeScript compatibility** | 6.0.3 (`typescript` package) | Active | 🟢 Low | Retained for tooling that requires the TypeScript 6 package/API. |
| **MCP SDK** | 1.32.3 | Active | 🟡 Medium | Track protocol evolution and update the pinned package version. |
| **Zod** | 4.6.7 | Active | 🟢 Low | Follow supported releases and update the pinned package version. |
| **Vitest** | 5.1.2 | Active | 🟢 Low | Follow supported releases and update the pinned package version. |
| **npm** | >=10.0.0 | Active | 🟢 Low | Use a supported npm release meeting the package engine requirement. |
| **GitHub Actions** | Latest | Indefinite | 🟢 Low | Pin action versions |
| **GitHub-hosted runner** | ubuntu-26.04 | April 2029+ | 🟢 Low | Migrate to ubuntu-28.04 when available |

> ✅ **Node.js 26 is the current production baseline.** `package.json` declares Node.js `>=26.0.0` and npm `>=10.0.0`.
> ✅ **TypeScript 7.1.2 is the primary compiler.** TypeScript 6.0.3 remains installed as the `typescript` package for compatibility; package versions are declared in `package.json`.

### **📅 Key Dates**

| Event | Date | Action Required |
|-------|------|----------------|
| **Node.js 25 EOL** | **April 22, 2026** ✅ | **COMPLETED — Upgraded to Node.js 26** |
| **Node.js 26 release** | **April 22, 2026** ✅ | **COMPLETED — engines field and CI/CD updated** |
| **Node.js 26 LTS promotion** | **October 2026** ✅ | **COMPLETED — Continue monitoring upstream support** |
| Node.js 26 maintenance | October 2028 | Security-only updates; begin evaluating Node.js 27 |
| Node.js 27 Alpha opens | October 2026 | Begin CI testing on alpha channel (new release model) |
| Node.js 27 Current release | April 2027 | Stabilization; evaluate for production (new model: every release = LTS) |
| Node.js 27 LTS promotion | October 2027 | Begin production migration if Node.js 26 maintenance window is undesirable |
| Node.js 26 EOL | April 2029 | Must have migrated to Node.js 27+ |
| Node.js 28 Alpha opens | October 2027 | Monitor for early testing |
| Node.js 28 Current release | April 2028 | Next annual release (new model) |
| Node.js 27 EOL | April 2030 | 36 months total support |

> **Note:** Starting with Node.js 27, the release schedule changes to **one major release per year** with **every release becoming LTS**. See [Node.js Release Schedule Evolution](#-nodejs-release-schedule-evolution) for details.

---

## 🔄 Node.js Release Schedule Evolution

### **📢 New Release Model (Starting Node.js 27.x)**

In March 2026, the Node.js project [announced a fundamental change](https://nodejs.org/en/blog/announcements/evolving-the-nodejs-release-schedule) to its release schedule, effective from October 2026. This section documents the impact on the European Parliament MCP Server's lifecycle management.

#### **🔀 Old Model vs. New Model**

| Aspect | Old Model (≤ Node.js 26) | New Model (≥ Node.js 27) |
|--------|--------------------------|--------------------------|
| **Major releases per year** | 2 (April + October) | 1 (April) |
| **LTS eligibility** | Even-numbered only | **Every release** |
| **Odd-numbered releases** | Current only (no LTS) | N/A — distinction removed |
| **LTS promotion** | October (even releases) | October (all releases) |
| **Total support lifetime** | ~30 months (LTS only) | **36 months** (Current + LTS) |
| **Alpha channel** | None | **New:** Oct–Mar, semver-major allowed |
| **Version numbering** | Sequential (24, 25, 26…) | Calendar-year aligned (27 in 2027, 28 in 2028) |

#### **📊 New Release Phases**

| Phase | Duration | Description |
|-------|----------|-------------|
| **Alpha** | 6 months (Oct → Mar) | Early testing, semver-major changes allowed |
| **Current** | 6 months (Apr → Oct) | Stabilization, no new breaking changes |
| **LTS** | 30 months (Oct → EOL) | Long-term support with security fixes |
| **EOL** | — | No further support |
| **Total support** | **36 months** | From first Current release to End of Life |

#### **📈 Impact on This Project**

| Impact Area | Assessment | Action |
|-------------|-----------|--------|
| **Upgrade frequency** | 🟢 Positive | One major upgrade/year instead of two evaluation cycles |
| **LTS availability** | 🟢 Positive | Every release becomes LTS — no more skipping odd versions |
| **Alpha testing** | 🟡 Requires action | Must integrate alpha channel into CI for early bug detection |
| **Planning predictability** | 🟢 Positive | Calendar-year versioning simplifies upgrade scheduling |
| **Support window** | 🟢 Positive | 36-month total support provides longer runway |
| **Library compatibility** | 🟡 Monitor | Library authors encouraged to test on alpha early |

#### **🗓️ Node.js Release Timeline Visualization**

```mermaid
gantt
    title Node.js Release Lifecycle — Old vs. New Model
    dateFormat YYYY-MM-DD
    axisFormat %Y-%m

    section Historical (Node.js 25 — Odd/Current Only — EOL)
    Node.js 25 Current         :done, n25c, 2025-10-28, 2026-04-22
    Node.js 25 EOL             :crit, milestone, n25eol, 2026-04-22, 0d

    section Current Production (Node.js 26 — Last Even/LTS)
    Node.js 26 Current         :active, n26c, 2026-04-22, 2026-10-28
    Node.js 26 LTS             :n26lts, 2026-10-28, 2029-04-30
    Node.js 26 EOL             :crit, milestone, n26eol, 2029-04-30, 0d

    section New Model (Node.js 27)
    Node.js 27 Alpha           :n27a, 2026-10-01, 2027-03-31
    Node.js 27 Current         :n27c, 2027-04-01, 2027-10-01
    Node.js 27 LTS             :n27lts, 2027-10-01, 2030-04-01
    Node.js 27 EOL             :crit, milestone, n27eol, 2030-04-01, 0d

    section New Model (Node.js 28)
    Node.js 28 Alpha           :n28a, 2027-10-01, 2028-03-31
    Node.js 28 Current         :n28c, 2028-04-01, 2028-10-01
    Node.js 28 LTS             :n28lts, 2028-10-01, 2031-04-01
    Node.js 28 EOL             :crit, milestone, n28eol, 2031-04-01, 0d

    section EP MCP Server Strategy
    Production on Node.js 25 (EOL)  :done, ep25, 2025-10-28, 2026-04-22
    Upgrade to Node 26 (COMPLETED)  :done, ep26upgrade, 2026-04-22, 2026-05-05
    Production on Node.js 26   :active, ep26, 2026-05-05, 2027-10-01
    Nightly 27 CI Testing      :active, ep27nightly, 2026-05-05, 2027-04-01
    Alpha 27 CI Testing        :ep27alpha, 2026-10-01, 2027-04-01
    Node.js 27 Evaluation      :ep27eval, 2027-04-01, 2027-10-01
    Production on Node.js 27   :ep27prod, 2027-10-01, 2030-04-01
    Alpha 28 CI Testing        :ep28alpha, 2027-10-01, 2028-04-01
```

> **Source:** [Evolving the Node.js Release Schedule](https://nodejs.org/en/blog/announcements/evolving-the-nodejs-release-schedule) — see also [nodejs/Release#1113](https://github.com/nodejs/Release/issues/1113) for background discussion.

---

## 📋 Node.js Version Strategy

Following the **"Living on the Edge"** philosophy from [Vulnerability Management Policy](https://github.com/Hack23/ISMS-PUBLIC/blob/main/Vulnerability_Management.md):

1. **Track Supported Runtime:** Maintain the `>=26.0.0` production baseline declared in `package.json`
2. **LTS Track:** Node.js 26 entered LTS in October 2026; monitor upstream lifecycle and evaluate subsequent releases
3. **Alpha CI Integration:** Add Node.js alpha releases to CI matrix as soon as the alpha channel opens (per Node.js project guidance for library authors)
4. **Nightly CI Testing:** Node.js 27 nightly builds tested in CI integration-tests matrix (`continue-on-error: true`)
5. **Early Testing:** Begin production evaluation during the Current phase (April–October)
6. **Rapid Adoption:** Migrate to new LTS within 1 month of LTS promotion (October)
7. **CI Matrix:** Test against the supported Node.js 26 line and the next experimental release when available
8. **Automated Alerts:** Dependabot monitors for Node.js security updates

> ✅ **Node.js 26 upgrade COMPLETED (May 2026).** Node.js 25 (odd-numbered, Current-only) reached End-of-Life on April 22, 2026. Migration documented in the [Node.js 25 → 26 Transition Plan](#-nodejs-25--26-transition-plan-completed) below.

### **🔄 Upgrade Process (Updated for New Release Model)**

```
Phase 1 — Alpha Testing (Oct–Mar, 6 months before release)
  1. Add Node.js alpha to CI matrix (non-blocking)
  2. Report upstream bugs found during testing
  3. Track dependency compatibility with alpha

Phase 2 — Current Evaluation (Apr–Oct, pre-LTS)
  4. Promote alpha CI jobs to required status
  5. Run full test suite (unit + E2E) on Current release
  6. Benchmark performance against current LTS
  7. Review breaking changes and update code as needed

Phase 3 — LTS Migration (Oct, on LTS promotion)
  8. Update engines field in package.json
  9. Update GitHub Actions workflow matrix
  10. Run: npm install (rebuild native modules if any)
  11. Run: npm run test:all && npm run lint (full validation)
  12. Update documentation (README, DEVELOPER_GUIDE, this EOL Strategy)
  13. Publish new npm version
```

---

## 🗺️ Node.js Transition Roadmap

### **📋 Node.js 25 → 26 Transition Plan (COMPLETED)**

> ✅ **Node.js 26 upgrade COMPLETED** — Executed May 2026. Node.js 25 (odd-numbered, Current-only) reached EOL on April 22, 2026 when Node.js 26 released.

| Phase | Timeline | Actions | Risk |
|-------|----------|---------|------|
| **Historical Production** | Oct 2025 – Apr 2026 | Node.js 25.x Current in production | ✅ **COMPLETED** |
| **Day 0: Node.js 26 Release** | April 22, 2026 | Updated `package.json` engines, all CI/CD workflows, devcontainer | ✅ **COMPLETED** |
| **Validation** | April–May 2026 | Full test suite, lint, build on Node.js 26; published new npm version | ✅ **COMPLETED** |
| **Production on Node.js 26** | May 2026+ | Node.js 26 in production; Node.js 25 fully retired | ✅ **CURRENT** |
| **Node.js 26 LTS** | October 2026 | LTS promotion confirmed; 36-month runway from April 2026 | 🟢 Upcoming |

#### **📋 Node.js 26 Upgrade Checklist (COMPLETED)**

```
Upgrade to Node.js 26 (COMPLETED — May 2026):
  ✅ Step 1:  Updated package.json engines: "node": ">=26.0.0"
  ✅ Step 2:  Updated all GitHub Actions workflows: node-version: "26"
  ✅ Step 3:  Updated .devcontainer/devcontainer.json: node version 26
  ✅ Step 4:  Updated documentation: README.md, DEVELOPER_GUIDE.md, LOCAL_TESTING.md, etc.
  ✅ Step 5:  Updated End-of-Life-Strategy.md: Technology Lifecycle Matrix and roadmap
  ✅ Step 6:  Updated WORKFLOWS.md, FUTURE_WORKFLOWS.md
  ✅ Step 7:  Ran: npm ci (rebuilt any native modules)
  ✅ Step 8:  Ran: npm test (full test suite — 1130+ unit tests and 71 E2E tests passed)
  ✅ Step 9:  Ran: npm run lint (zero warnings)
  ✅ Step 10: Ran: npm run build (TypeScript compilation succeeded)
  ✅ Step 11: Ran: npm run knip (no unused exports)
  ✅ Step 12: Added Node.js 27 nightly to CI matrix (integration-tests.yml)

Next Steps:
  ⏳ Step 13: Publish updated npm package with Node.js 26 as minimum engine
  ⏳ Step 14: Verify npm package installs correctly on Node.js 26
  ⏳ Step 15: Monitor CI/CD pipelines green on Node.js 26
```

### **📋 Node.js 26 → 27 Transition Plan**

| Phase | Timeline | Actions | Risk |
|-------|----------|---------|------|
| **Current Production** | Apr 2026 – Oct 2027 | Node.js 26 LTS in production | 🟢 Low |
| **Alpha 27 CI** | Oct 2026 – Mar 2027 | Add `27.0.0-alpha.*` to CI matrix (non-blocking) | 🟢 Low |
| **Current 27 Eval** | Apr 2027 – Oct 2027 | Test on Node.js 27.x Current; fix compatibility issues | 🟡 Medium |
| **LTS 27 Migration** | Oct 2027 | Upgrade production to Node.js 27 LTS | 🟡 Medium |
| **Node.js 26 Sunset** | Apr 2029 | Node.js 26 reaches EOL; must be fully on 27+ | 🟢 Low (if planned) |

### **🧪 Node.js 27 Alpha Integration Strategy**

Per the Node.js project's guidance, **library authors should integrate Alpha releases into CI as early as possible** to report bugs before they affect users. As an npm-published MCP server, this project will:

1. **Add alpha CI job** (non-blocking, `continue-on-error: true`) when Node.js 27 alpha opens in October 2026
2. **Report regressions** upstream to Node.js via GitHub issues
3. **Track breaking V8 changes** that may affect TypeScript compilation or runtime behavior
4. **Monitor MCP SDK compatibility** with the new Node.js version
5. **Validate Zod runtime behavior** under new V8 engine optimizations

### **📊 Full Node.js Roadmap Projections (2026–2031)**

| Year | Node.js Version | Release Date | Phase | Action for this Project |
|------|----------------|-------------|-------|-------------------------|
| **2025–2026** | **25.x** | Oct 2025 | ✅ EOL Apr 2026 | **COMPLETED — upgraded to 26** |
| **2026** | **26.x** | Apr 22, 2026 | ✅ Current → LTS (Oct 2026) | **CURRENT PRODUCTION — Node.js 27 nightly in CI** |
| **2026** | 27.x Nightly | Active | 🧪 Nightly builds | **ACTIVE — nightly CI testing (`continue-on-error: true`)** |
| **2026** | 27.x Alpha | Oct 2026 | Alpha | Add to CI matrix (non-blocking) |
| **2027** | 27.x | Apr 2027 | Current → LTS (Oct 2027) | Evaluate; new release model (every version = LTS) |
| **2027** | 28.x Alpha | Oct 2027 | Alpha | Add to CI matrix (non-blocking) |
| **2028** | 28.x | Apr 2028 | Current → LTS (Oct 2028) | Evaluate for migration from 27.x |
| **2029** | **Node.js 26 EOL** | Apr 2029 | — | Must be fully on 27+ before this date |
| **2029** | 29.x Alpha | Oct 2028 | Alpha | Add to CI matrix |
| **2030** | **Node.js 27 EOL** | Apr 2030 | — | Must be fully on 28+ before this date |
| **2031** | **Node.js 28 EOL** | Apr 2031 | — | Must be fully on 29+ before this date |

> **Note:** Starting with Node.js 27 (released April 2027), the release schedule changes to **one major release per year** with **every release becoming LTS**. See [Node.js Release Schedule Evolution](#-nodejs-release-schedule-evolution) for details.

---

## 🛡️ Dependency EOL Monitoring

### **🤖 Automated Monitoring**

| Tool | Purpose | Frequency |
|------|---------|-----------|
| Dependabot | Dependency version updates | Daily |
| npm audit | Vulnerability scanning | Per CI/CD run |
| OpenSSF Scorecard | Project health monitoring | Weekly |
| GitHub Security Advisories | CVE notifications | Real-time |

### **📋 Manual Reviews**

| Activity | Frequency | Owner |
|----------|-----------|-------|
| Dependency audit | Quarterly | Development team |
| Node.js roadmap review | Semi-annual | Tech lead |
| MCP protocol evolution | Quarterly | Development team |
| EP API changes | Monthly | Development team |

---

## 📦 npm Package Lifecycle

### **📋 Version Strategy**

| Phase | Version Range | Support Level |
|-------|-------------|---------------|
| Active Development | Current major | Full support |
| Maintenance | Previous major | Security fixes only |
| Deprecated | Older versions | No support, deprecation notice |
| Archived | N/A | npm deprecation, GitHub archive |

### **⚠️ Deprecation Process**

1. **Notice Period:** 6 months before EOL
2. **npm Deprecation:** `npm deprecate` with migration instructions
3. **README Update:** Clear deprecation banner
4. **GitHub Archive:** Repository archived with read-only access
5. **Documentation:** Preserved for reference

---

## 🚨 EOL Trigger Criteria

The project reaches End-of-Life when any of the following occur:

| Trigger | Description | Impact |
|---------|-------------|--------|
| 🔌 MCP Protocol Obsolescence | MCP protocol replaced by successor | Architecture rewrite required |
| 🏛️ EP API Discontinued | European Parliament data API shut down | Core functionality lost |
| 📦 Node.js Platform EOL | No supported Node.js LTS available | Runtime unavailable |
| 🔒 Unresolvable Security Issue | Critical vulnerability with no fix | Security risk unacceptable |
| 👥 Maintainer Unavailability | No active maintainers for > 12 months | No security updates |

---

## 🔧 Migration Procedures

### **Node.js Version Upgrade (Current Baseline — Node.js 26+)**

The package declares Node.js `>=26.0.0` as its minimum runtime. Node.js 26 entered LTS in October 2026; the completed Node.js 25-to-26 transition is recorded above. Future runtime changes should update the `engines` field, CI configuration, and this strategy together.

```
COMPLETED: Upgrade to Node.js 26 (May 2026):
  ✅ Step 1: Updated package.json engines: "node": ">=26.0.0"
  ✅ Step 2: Updated GitHub Actions workflows: node-version: "26"
  ✅ Step 3: Updated .devcontainer: node version 26
  ✅ Step 4: Ran: npm ci (rebuilt native modules if any)
  ✅ Step 5: Ran: npm test (full test suite — 1130+ unit tests and 71 E2E tests)
  ✅ Step 6: Ran: npm run lint (code quality check)
  ✅ Step 7: Ran: npm run build (TypeScript compilation)
  ✅ Step 8: Updated all documentation (README, DEVELOPER_GUIDE, this EOL Strategy)
  ✅ Step 9: Added Node.js 27 nightly to integration-tests CI matrix
```

### **Node.js Version Upgrade (New Annual Release Model — Node.js 27+)**

Starting with Node.js 27+, upgrades follow the new **annual release cadence** with a 6-month alpha → 6-month Current → 30-month LTS lifecycle:

```
Pre-Migration (Alpha Phase, Oct–Mar):
  Step 1: Add alpha version to CI matrix as non-blocking job
  Step 2: Monitor test failures and file upstream issues
  Step 3: Track dependency compatibility reports

Migration (On LTS Promotion, October):
  Step 4: Update package.json engines field to new LTS version
  Step 5: Update GitHub Actions workflow (Node.js version matrix)
  Step 6: Run: npm install (rebuild native modules if any)
  Step 7: Run: npm test (full test suite — 1130+ unit tests and 71 E2E tests)
  Step 8: Run: npm run lint (code quality check)
  Step 9: Run: npm run build (TypeScript compilation)
  Step 10: Update documentation (README, DEVELOPER_GUIDE, End-of-Life-Strategy.md)
  Step 11: Publish new npm version

Post-Migration Validation:
  Step 12: Verify npm package installs correctly on new Node.js version
  Step 13: Test MCP client connectivity (stdio transport)
  Step 14: Monitor production for 1 week before removing old Node.js from CI
```

### **TypeScript Version Upgrade**

The current compiler is TypeScript 7.1.2, installed through the `typescript-7` npm alias and used by the build and type-check scripts. TypeScript 6.0.3 remains installed as the `typescript` package for tooling that still requires the TypeScript 6 package/API.

```
Step 1: Update the pinned compiler alias/version in package.json
Step 2: Review tsconfig.json and compiler options for compatibility
Step 3: Run build, type-check, lint, and the full test suite
Step 4: Update this strategy and README.md to match package.json
Step 5: Publish the validated release
```

### **MCP SDK Upgrade**

```
Step 1: Review MCP SDK changelog for breaking changes
Step 2: Update @modelcontextprotocol/sdk dependency
Step 3: Update tool/resource registrations if needed
Step 4: Run E2E tests with MCP client
Step 5: Update API documentation
Step 6: Publish new version
```

---

## 📊 Archive & Preservation

### **📦 Archive Checklist**

| Item | Action | Status |
|------|--------|--------|
| npm deprecation notice | `npm deprecate` with message | On EOL |
| GitHub repository archive | Set repository to archived | On EOL |
| README deprecation banner | Add clear deprecation notice | On EOL |
| Documentation preservation | Docs remain accessible | Permanent |
| Release artifacts | GitHub releases preserved | Permanent |
| SBOM records | Final SBOM archived | On EOL |

### **🔒 GDPR Compliance**

- No personal data stored in the application
- EP data is publicly available parliamentary records
- No user accounts or tracking data to delete
- Repository archives comply with data retention policies

---

## 🔗 Policy Alignment

| ISMS Policy | Relevance | Link |
|-------------|-----------|------|
| 🔍 Vulnerability Management | "Living on the Edge" philosophy | [Vulnerability_Management.md](https://github.com/Hack23/ISMS-PUBLIC/blob/main/Vulnerability_Management.md) |
| 🔒 Secure Development | Technology lifecycle requirements | [Secure_Development_Policy.md](https://github.com/Hack23/ISMS-PUBLIC/blob/main/Secure_Development_Policy.md) |
| 🔄 Backup & Recovery | Archive and preservation | [Backup_Recovery_Policy.md](https://github.com/Hack23/ISMS-PUBLIC/blob/main/Backup_Recovery_Policy.md) |
| 🏷️ Classification | Impact-driven lifecycle decisions | [CLASSIFICATION.md](https://github.com/Hack23/ISMS-PUBLIC/blob/main/CLASSIFICATION.md) |
| 🌐 Open Source Policy | OSS governance and lifecycle | [Open_Source_Policy.md](https://github.com/Hack23/ISMS-PUBLIC/blob/main/Open_Source_Policy.md) |

---

## 📚 Related Documents

| Document | Description | Link |
|----------|-------------|------|
| 🛡️ Security Architecture | Current security controls | [SECURITY_ARCHITECTURE.md](SECURITY_ARCHITECTURE.md) |
| 🎯 Threat Model | Risk assessment | [THREAT_MODEL.md](THREAT_MODEL.md) |
| 🔄 Business Continuity Plan | Recovery procedures | [BCPPlan.md](../_media/BCPPlan.md) |
| 💰 Financial Security Plan | Cost planning | [FinancialSecurityPlan.md](../_media/FinancialSecurityPlan.md) |
| ⚡ Performance Testing | Benchmarks & analysis | [performance-testing.md](../_media/performance-testing.md) |
| 🏛️ Architecture | System design | [ARCHITECTURE.md](ARCHITECTURE.md) |

---

## 📝 Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-02-20 | CEO | Initial EOL strategy — technology stack analysis, lifecycle matrix, dependency monitoring, migration procedures |
| 2.0 | 2026-03-12 | CEO | Major update: Node.js new release schedule (one major/year, every release LTS, alpha channel); added transition roadmap, Gantt timeline, release model comparison; updated version strategy for alpha CI integration; aligned with [nodejs/Release#1113](https://github.com/nodejs/Release/issues/1113) |
| 3.0 | 2026-03-18 | CEO | **Node.js 25 migration:** Updated current production runtime to Node.js 25.x (Current); added urgent Node.js 26 upgrade plan (≈ April 22, 2026 — 2-week target); expanded full Node.js roadmap projections 2026–2031; updated Technology Lifecycle Matrix with Node.js 25 EOL risk; added Node.js 25 → 26 transition checklist; updated Gantt chart with Node.js 25 EOL and Node.js 26 LTS timeline |
| 3.1 | 2026-04-21 | CEO | Documentation review — verified accuracy of current state; confirmed Node.js 25 EOL is imminent (Node.js 26 releasing this week, ≈ April 22, 2026); updated test count references from "2500+/2600+" to "1130+ unit tests and 71 E2E tests"; aligned references with ARCHITECTURE.md and WORKFLOWS.md |
| 3.2 | 2026-05-05 | CEO | **Node.js 26 migration COMPLETED:** Updated production runtime to Node.js 26.x; retired Node.js 25 (EOL April 22, 2026); updated Technology Lifecycle Matrix, Gantt chart, Key Dates, Version Strategy; added Node.js 27 nightly CI testing to integration-tests.yml matrix (`continue-on-error: true`); marked Node.js 25 → 26 transition checklist as completed |
| 3.3 | 2026-06-13 | CEO | **Ubuntu 26.04 runner migration COMPLETED:** All 14 GitHub Actions workflows updated from `ubuntu-latest` to `ubuntu-26.04`; added GitHub-hosted runner row to Technology Lifecycle Matrix; updated WORKFLOWS.md SLSA table |
| 3.4 | 2026-12-31 | CEO | Refreshed the documented stack from `package.json`: Node.js/npm requirements, TypeScript 7 primary compiler and TypeScript 6 compatibility version, and pinned MCP SDK, Zod, and Vitest versions; marked Node.js 26 LTS promotion complete |
| 3.5 | 2026-12-31 | CEO | Updated TypeScript compiler dependencies to TypeScript 7.1.2 primary and TypeScript 6.0.3 compatibility; synchronized stack references with `package.json` |

---

<p align="center">
  <em>This EOL strategy is maintained as part of the <a href="https://github.com/Hack23/ISMS-PUBLIC">Hack23 AB ISMS</a> framework.</em><br>
  <em>Licensed under <a href="../_media/LICENSE.md">Apache-2.0</a></em>
</p>
