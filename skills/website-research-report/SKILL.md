---
name: website-research-report
description: Generate structured website or web-application research reports for education and research purposes only. Use when Codex is asked to analyze a website/domain/URL, compare or document a reference system, investigate product workflows, produce research notes or technical reports from a site, or request missing access parameters such as login credentials, test accounts, CAPTCHA/2FA assistance, scope, or output filename before continuing.
---

# Website Research Report

## Purpose

Use this skill to turn a website, web app, SaaS backoffice, portal, or reference system into a structured research report. The workflow is for education and research purposes only. Do not use it for commercial exploitation, credential misuse, bypassing access controls, scraping private data at scale, or performing business operations inside third-party systems.

## Core Rules

- Keep activity read-only by default.
- State and respect the research/education scope in the report.
- Do not perform purchases, submissions, mutations, exports, deletions, bulk scraping, spam, rate-limit bypass, vulnerability exploitation, or privilege escalation.
- Do not bypass CAPTCHA, MFA, paywalls, robots controls, or authorization boundaries. Ask the user to complete interactive verification when needed.
- Do not write credentials, session tokens, cookies, API keys, or raw personal data into reports or repo files.
- Mask personal data in examples, especially phone numbers, emails, IDs, names when not essential, addresses, and payment details.
- Separate confirmed observations from inferences and recommendations.
- When working inside a codebase, read the local `README.md` and project instructions first and follow local editing/testing rules.

## Input Collection

Before researching, identify whether required parameters are present.

Required:

- Target website/domain/URL.
- Research goal or report type if the user gave one; otherwise infer a general website research report.

Conditionally required:

- Account username/password or test account when the site is login-only.
- CAPTCHA, email/SMS code, QR login, or 2FA assistance when interactive verification blocks access.
- Permission confirmation when the user asks to access non-public or authenticated content.
- Scope boundary when the site contains sensitive user/admin data.

Optional:

- Output file path, for example `example_web.md`, `example_project.md`, or `docs/site-research.md`.
- Audience: technical, product, teaching, research, compliance, sales, or mixed.
- Focus modules: user journey, information architecture, API contracts, UI/UX, business process, security posture at a high level, data model, pricing, onboarding, admin workflows.
- Comparison target: local project routes/files or another site.
- Language and depth.

If required data is missing, ask concise questions before proceeding. Example:

> I can analyze the public pages from the domain now. If you need the logged-in workflow, please provide a test account and tell me whether CAPTCHA/2FA requires your manual input.

## Research Workflow

1. Establish scope.
   - Confirm the site URL.
   - Identify whether the task is public-page research, authenticated workflow research, competitive/reference analysis, or local-project mapping.
   - Record the intended education/research purpose.

2. Inspect public surface.
   - Open the site and note title, product/category, public routes, visible navigation, calls to action, docs/help links, pricing, login/register entry points, and robots-like constraints if visible.
   - Identify whether the site is static, server-rendered, SPA, mobile-first, or API-driven when this can be observed without intrusive probing.
   - If the site shows "browser version too low", "HTML5 player not supported", or a similar compatibility warning, follow the browser compatibility workflow below before treating the page as unavailable.

3. Handle authentication.
   - If public content is enough, continue without login.
   - If login is necessary and credentials are absent, ask for a test account.
   - If credentials are provided, use them only for the current research session.
   - If CAPTCHA/2FA appears, ask the user to complete it or provide a one-time code.
   - If login fails, report the exact non-sensitive failure condition and stop or fall back to public analysis.

4. Explore authenticated workflows read-only.
   - Capture navigation, roles, module names, workflow states, list filters, detail pages, settings surfaces, dashboards, and help text.
   - Prefer counts, field names, status labels, and masked samples over raw records.
   - Avoid export buttons unless the user explicitly asks and the data owner authorizes it.
   - Do not create, edit, delete, approve, pay, send messages, submit forms, or trigger irreversible actions.

5. Infer technical architecture carefully.
   - Record observable facts: framework hints, network endpoint shape, request method, auth mechanism, route structure, asset names, response formats.
   - Use browser/devtools/network observations only to document high-level contracts and workflow shape.
   - Do not probe for vulnerabilities or enumerate hidden endpoints beyond what normal app navigation reveals.
   - Mark anything inferred as an inference.

6. Map to a local project when requested.
   - Read local README/project docs first.
   - Map website modules to local routes, components, controllers, services, data models, or planned architecture.
   - Identify implementation gaps, useful reference patterns, and demo-data needs.
   - Follow local repository instructions for documentation edits and testing.

7. Produce the report.
   - Use the requested output path if provided.
   - If no file path is requested, answer in chat or propose a path.
   - Keep source notes concise and mask sensitive values.
   - Include a limitations section describing blocked pages, missing credentials, unavailable CAPTCHA/2FA, or inaccessible modules.

## Browser Compatibility Workflow

Use this workflow when a site blocks the default browser environment with messages such as "browser version too low", "unsupported browser", "HTML5 player not supported", or when a modern public site renders a degraded fallback page.

Enhanced browser mode:

- Prefer a real, up-to-date system Chrome or Edge browser through Playwright headed mode.
- Prefer `channel: 'chrome'` or `channel: 'msedge'` over Playwright's bundled Chromium when video, DRM, codec, or strict browser checks are involved.
- Use a normal viewport, locale, timezone, and modern user agent that match the target audience, for example Simplified Chinese locale and Asia/Shanghai timezone for mainland China sites.
- Keep the session read-only unless the user explicitly authorized a specific action.
- If CAPTCHA, QR login, SMS, email code, or MFA appears, ask the user to complete it manually. Do not bypass it.
- Record the original compatibility warning and the enhanced-browser result in the report's limitations or access notes.

Example Playwright settings for authorized education/research browsing:

```ts
import { chromium } from 'playwright';

const browser = await chromium.launch({
  channel: 'chrome',
  headless: false,
});

const context = await browser.newContext({
  locale: 'zh-CN',
  timezoneId: 'Asia/Shanghai',
  viewport: { width: 1440, height: 900 },
  userAgent:
    'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/125.0.0.0 Safari/537.36',
});

const page = await context.newPage();
await page.goto('https://example.com/', { waitUntil: 'domcontentloaded' });
```

## Report Template

Use this structure by default and adapt to the site type:

```markdown
# 网站科研调研报告

## 研究目的与范围
## 目标网站概览
## 访问方式与限制
## 信息架构与导航
## 关键用户角色
## 核心用户旅程
## 主要业务/产品流程
## 页面与功能模块清单
## 数据对象与状态流转
## 可观察技术架构
## API/网络交互观察
## UI/UX 与交互模式
## 权限、隐私与安全边界观察
## 与本地项目的映射
## 可复用设计模式
## 风险、限制与未确认事项
## 后续研究问题
```

## Local Project Mapping Template

When mapping a researched site to a local implementation, include:

- Reference site module.
- Local route/component/file.
- Backend/controller/service/storage owner.
- Key data objects and state transitions.
- Needed API/DTO contract.
- Demo-data requirement.
- Open question or risk.

Example table:

```markdown
| Reference module | Local target | Backend boundary | Data objects | Notes |
| --- | --- | --- | --- | --- |
| Lead management | `/manage/admissions/...` | `core/controllers/...` | Lead, follow-up, assignment | Need status mapping. |
```

## Missing Parameter Prompts

Use direct prompts when blocked:

- Domain missing: `请提供需要调研的网站域名或完整 URL。`
- Login needed: `该站点需要登录才能查看核心流程。请提供测试账号/密码，或确认只分析公开页面。`
- CAPTCHA/2FA needed: `登录被验证码或二次验证阻止。请手动完成验证，或提供一次性验证码。`
- Scope unclear: `请说明本次科研/教学报告重点：用户流程、技术架构、UI/UX、业务流程、还是与本项目映射？`
- Output path missing: `请提供报告输出路径；如果没有偏好，我会使用项目根目录下的 site_research_report.md。`

## Quality Bar

- The report must be useful without redoing the website exploration.
- The scope must explicitly say it is for education/research.
- The report must describe access limitations honestly.
- The report must avoid raw credentials, tokens, and sensitive personal data.
- Technical claims must be grounded in observed behavior or clearly labeled as inference.
- For local-project handoff, the report must include concrete file/route/API boundaries where discoverable.
