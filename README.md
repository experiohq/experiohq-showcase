# Experio / Az Ahlesh — Product engineering showcase

[English](#product-context) · [فارسی](#معرفی-فارسی) · [Organization](https://github.com/experiohq)

**Stage:** In development; staged launch planned  
**Product engineering and technical direction:** [Mohsen Mousavi (Seyed Mohsen Mousavi Moghaddam)](https://github.com/SeyedMohsenMousaviMoghaddam)

## Product context

Experio (Persian brand: از اهلش, Az Ahlesh) is a startup in development for discovering and documenting first-hand experience. The product vision combines experience sharing and contributor income, expert consultation and income, and a shared reviews API for online businesses.

## Engineering challenge

Making experience useful for real decisions while separating evidence and credibility from popularity or payment. The broader business vision is distinct from the initial product scope.

## My contribution

Mohsen Mousavi leads product engineering: product problem framing, trust model, scope decisions, interface and API planning, architecture and AI-assisted delivery. The product is in development; no user volumes, revenue or commercial-launch results are asserted.

## Engineering decisions and work

| Area | Product engineering perspective |
|---|---|
| **Experience-first** | Make the first-hand account useful for a decision; evidence and support are not the same as votes or payments. |
| **Incremental launch** | Keep the initial experience workflow narrower than the full consultation, monetization and review-infrastructure roadmap. |
| **API contracts** | The architectural proposal separates runtime responsibilities, treats the API contract as a source of consistency, and plans RTL-first web experiences. |
| **AI boundaries** | AI support is a planned product capability with explicit boundaries; it should assist understanding rather than label paid or popular content as truth. |

### Conceptual product map

The diagram is a public, simplified illustration of product responsibilities, not an internal deployment diagram or a claim that every part is released.

```mermaid
flowchart LR
  A[First-hand experience] --> B[Experience discovery]
  C[Expert consultation - roadmap] --> B
  B --> D[Useful decision context]
  E[Shared review API - roadmap] --> F[Online businesses]
```

## Evidence and limits

Product requirements, architecture decisions and workflow documentation describe a prototype-to-pilot approach, an RTL-first experience and an API-oriented design. Some design decisions remain proposals; the public document does not present them as shipped capabilities.

**Public scope:** This is a curated product-engineering case study, not an open-source release of the underlying product. Where a capability is still in design or development, it is described as such. Private source code, internal architecture details and confidential data remain private. Quantitative outcomes are not stated without a verified baseline and measurement.

## Related work

[Parto Arad company portfolio](https://github.com/PartoArad/arad-showcase) · [Personal engineering portfolio](https://github.com/SeyedMohsenMousaviMoghaddam) · [LinkedIn](https://www.linkedin.com/in/seyedmohsenmousavi/)

---

## معرفی فارسی

**از اهلش** — نمونه‌کار مهندسی محصول

از اهلش، با نام پروژه Experio، استارت‌آپی در حال توسعه برای ثبت و یافتن تجربه‌های واقعی است. چشم‌انداز آن سه مسیر دارد: کسب درآمد از ثبت تجربه، مشاوره و کسب درآمد متخصصان، و API اشتراکی نظرات کاربران برای کسب‌وکارهای آنلاین.

نقش محسن موسوی: طراحی و مهندسی محصول از تعریف مسئله و اعتماد تا تعیین دامنه، برنامه عرضه، طراحی API و معماری همراه با توسعه مبتنی بر AI.

تمرکز مهندسی: تجربه دست‌اول، مفیدبودن برای تصمیم کاربران، تفکیک اعتبار تجربه از رأی یا پرداخت، نسخه اولیه محدودتر از چشم‌انداز نهایی، تجربه فارسی راست‌به‌چپ و طراحی API. قابلیت‌های برنامه‌ریزی‌شده به‌عنوان قابلیت عرضه‌شده معرفی نمی‌شوند.

**وضعیت:** محصول در حال توسعه است؛ عرضه تجاری، درآمد، تعداد کاربران و قابلیت‌های عملیاتی تأییدنشده ادعا نمی‌شوند.

این مخزن معرفی عمومی و خلاصه‌ای از مسیر مهندسی محصول است؛ کد محصول، داده محرمانه، جزئیات زیرساخت و نتایج تأییدنشده منتشر نشده‌اند.

[پروفایل محسن موسوی](https://github.com/SeyedMohsenMousaviMoghaddam) · [لینکدین](https://www.linkedin.com/in/seyedmohsenmousavi/) · [سازمان گیت‌هاب](https://github.com/experiohq)
