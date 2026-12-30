# MetricLedger &amp; MetricLedger MCP Server — Enterprise Financial Suite &amp; AI Agent Tools

**Live Platform:** [metricledgerhq.com](https://metricledgerhq.com/) • **MCP Server Guide:** [metricledgerhq.com/mcp](https://metricledgerhq.com/mcp/) • **MCP Endpoint:** `https://mcp.metricledgerhq.com/mcp` • **Role:** Solutions Architect &amp; Creator • **Focus:** MCP • Cloudflare Workers • FinOps • Deterministic Systems

---

## English Overview

**MetricLedger** is a suite of **25 free, deterministic enterprise calculators** across five high-stakes decision domains — built for CTOs, CFOs, founders, and real estate investors who need auditable math instead of broken spreadsheets or AI guesswork.

### Official MetricLedger MCP Server (28 Live Tools for AI Agents)
- **Zero-Auth Remote Endpoint:** `https://mcp.metricledgerhq.com/mcp` (Stateless Streamable HTTP on Cloudflare Workers, `/health` check available).
- **28 Read-Only Zod-Validated Tools:** Exposes all 25 calculators (`calc_llm_api_roi`, `calc_gpu_cloud_vs_onprem`, `calc_llm_vram_sizing`, `calc_cloud_tco_egress`, `calc_us_llc_vs_scorp`, `calc_cap_rate_dscr`, etc.) plus 3 discovery &amp; 2026 benchmark tools (`list_metricledger_tools`, `get_comparison_benchmark`, `get_pricing_benchmarks`).
- **Client Compatibility:** Verified out-of-the-box in **Claude** (Custom Connector with No Sign-In), **Cursor**, **Windsurf**, and **Claude Code CLI** — zero prompt or PII storage.

### Key Architectural Decisions
- **100% Client-Side Privacy:** Sensitive cloud bills, payroll figures, and financial assumptions never leave the user's browser.
- **Deterministic Math (2026 Benchmarks):** Live, auditable pricing and tax formulas across AWS/GCP, GPUs, LLM APIs, compliance audits, and US/EU tax rules.
- **Shareable URL State:** Every scenario encodes directly into the URL for instant executive review (CFO/CTO/Client) with zero sign-up.

### 5 Core Domains
1. **AI & Automation ROI:** LLM API costs, RAG vs. Fine-Tuning, GPU Cluster TCO (On-Prem vs. Cloud).
2. **Cloud & Cybersecurity:** Cross-cloud Egress, Multi-Cloud DR (Pilot Light vs. Active-Active), SOC 2 Type II & ISO 27001 compliance budgeting.
3. **Global Tax & Hiring:** LLC vs. S-Corp, Global EOR vs. Direct Contractor, Merchant of Record (Paddle/Lemon Squeezy) vs. Direct Stripe + VAT.
4. **Real Estate & Finance:** Cost Segregation & Bonus Depreciation, DSCR, Cap Rate, Rental ROI, 1031 Exchange.
5. **Legal & Commercial Insurance:** Data Breach Cost, SaaS SLA Penalties, IP & Commercial Coverage.

```mermaid
flowchart LR
    U[Executive / CTO / CFO] --> UI[Client-Side Calculator UI]
    AI[Claude / Cursor / AI Agent] -->|Streamable HTTP MCP| MCP[Cloudflare Worker MCP Server]
    UI --> ENG[Shared Deterministic Formula Core<br/>2026 Benchmarks]
    MCP --> ENG
    ENG --> OUT[Auditable Results & ROI Model]
```

### Leadership & Product Ownership
- Defined product positioning, calculation accuracy benchmarks, and zero-friction UX strategy.
- Authored bilingual executive case studies explaining trade-offs (e.g., EOR vs. Contractor, SOC 2 dual-audit overlap, Pilot Light DR savings).

---

<div dir="rtl" align="right">

## نبذة بالعربية — منصة MetricLedger وخادم MCP الرسمي

**MetricLedger** هي منصة تضم **25 أداة وحاسبة مالية وتقنية قطعية مجانية**، بالإضافة إلى **خادم MetricLedger MCP الرسمي** (`https://mcp.metricledgerhq.com/mcp`) الذي يتيح لـ Claude وCursor ووكلاء الذكاء الاصطناعي استدعاء **28 أداة موثقة للقراءة فقط** بمعايير 2026 بدلاً من تخمينات النماذج اللغوية.

### أبرز القرارات الهندسية وخادم MCP
- **خادم MCP بلا خادم ومجاني بدون مصادقة:** يعمل على **Cloudflare Workers** عبر Streamable HTTP مع التحقق الصارم عبر **Zod** ولا يحتفظ بأي بيانات أو مدخلات (`Stateless & Read-Only`).
- **نواة حسابية موحدة (`Shared Core`):** واجهة الويب وخادم الـ MCP يستدعيان نفس معادلات TypeScript الدقيقة (تكاليف LLM وVRAM، تجمعات GPU، ضرائب LLC/S-Corp، وDSCR العقاري).
- **دليل الربط الرسمي:** [`metricledgerhq.com/mcp/`](https://metricledgerhq.com/mcp/) لربط Claude وCursor وClaude Code CLI في ثوانٍ.

**MetricLedger** هي منصة تضم **25 أداة وحاسبة مالية وتقنية قطعية مجانية** تغطي خمسة قطاعات حيوية، صُممت لمساعدة المدراء التنفيذيين (CTOs / CFOs) ورواد الأعمال على اتخاذ قرارات مبنية على رياضيات دقيقة ومعايير 2026 بدلاً من التخمينات أو هلوسات الذكاء الاصطناعي.

### أبرز القرارات الهندسية
- **خصوصية 100% داخل المتصفح:** لا تغادر البيانات المالية الحساسة جهاز المستخدم ولا تُخزّن في أي خادم.
- **حسابات قطعية موثقة:** معادلات واضحة قابلة للتدقيق مبنية على تسعيرات وأنظمة 2026.
- **مشاركة السيناريو عبر الرابط:** حفظ كل المدخلات والنتائج في رابط مباشر لمشاركته فوراً مع أصحاب القرار دون تسجيل دخول.

### القطاعات الخمسة
1. **الذكاء الاصطناعي والأتمتة:** تكلفة LLM APIs، مقارنة RAG مقابل Fine-Tuning، وتكلفة خوادم GPU.
2. **السحابة والأمن السيبراني:** تكاليف نقل البيانات (Egress)، التعافي من الكوارث متعدد السحابات (DR)، وميزانيات SOC 2 وISO 27001.
3. **الضرائب والتوظيف العالمي:** EOR مقابل المتعاقد الدولي، ومقارنة Merchant of Record مع Stripe المباشر.
4. **العقار والتمويل:** دراسات فصل التكاليف والإهلاك (Cost Segregation)، وDSCR وCap Rate.
5. **القانون والتأمين التجاري:** تكلفة خرق البيانات وغرامات SLA.

</div>
