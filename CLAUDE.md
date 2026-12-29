# CLAUDE.md - AI Assistant Guide for Orc Hwang's Wiki

This document provides comprehensive guidance for AI assistants working on this personal wiki project.

---

## Project Overview

### Purpose

This is a **Jekyll-based personal wiki** designed for systematic development learning management. It helps developers track their learning journey using a "도장깨기" (achievement stamps) approach - marking off completed learning items like collecting stamps.

### Target Audience

Developers who want to:

- Track their learning progress systematically
- Build a knowledge base of technical topics
- Maintain a portfolio of completed learning items
- Create interconnected learning resources

### Core Philosophy

- **Progressive Learning**: Break down large topics into manageable items
- **Visual Progress**: Use checkboxes to show completion status
- **Interconnected Knowledge**: Link related posts together
- **Documentation as Learning**: Writing about topics reinforces understanding

---

## Project Architecture

### Technology Stack

- **Jekyll**: Static site generator
- **Markdown**: Content format (kramdown / GFM, Rouge syntax highlighting)
- **Liquid**: Templating language
- **JavaScript**: Client-side search, mobile menu, table of contents, Mermaid rendering
- **CSS**: Custom styling with CSS variables

### Key Features

1. **Category System**: Organize posts by major themes (Technology, Career, Language, Retrospec, BookLog), often nested (e.g. `Technology/Python`)
2. **Tag System**: Cross-reference posts by topics
3. **Series System**: Group sequential posts into a learning series (e.g. `Python-Essential`)
4. **Search**: Client-side search across all content
5. **Roadmap Tracking**: Master progress tracker with checkboxes
6. **Mermaid Diagrams**: Mermaid syntax rendered by Pele — token-themed (light/dark), zoom + ⛶ fullscreen viewer (see `MERMAID_USAGE.md`)
7. **CV Integration**: Professional portfolio page with auto-calculated career duration
8. **Responsive Design**: Mobile-friendly layout

### Directory Structure

```
.
├── _config.yml              # Site configuration (incl. career_start_date)
├── _includes/               # Reusable HTML components
│   ├── header.html          # Navigation + logo + search
│   └── footer.html          # Footer content
├── _layouts/                # Page templates
│   ├── default.html         # Base layout
│   ├── post.html            # Blog post layout
│   ├── tag_page.html        # Tag listing layout
│   ├── category_page.html   # Category listing layout
│   ├── series_page.html     # Series listing layout
│   └── cv.html              # CV page layout
├── _plugins/                # Custom Jekyll plugins
│   ├── tag_generator.rb         # Auto-generate tag pages
│   ├── category_generator.rb    # Auto-generate category pages
│   ├── series_generator.rb      # Auto-generate series pages
│   └── date_filters.rb          # career_duration Liquid filter (used in CV)
├── _posts/                  # All learning posts, organized by category dirs
│   ├── Technology/Python/       # categories: [Technology, Python]
│   ├── Technology/PostgreSQL/   # categories: [Technology, PostgreSQL]
│   ├── Technology/Rust/         # categories: [Technology, Rust]
│   ├── Technology/3D-Graphics/  # categories: [Technology, 3D-Graphics]
│   ├── Engineering/OO-Design/           # categories: [Engineering, OO-Design]
│   ├── Engineering/Architecture/        # categories: [Engineering, Architecture]
│   ├── Engineering/Testing-Refactoring/ # categories: [Engineering, Testing-Refactoring]
│   ├── Engineering/Process/             # categories: [Engineering, Process]
│   ├── Engineering/Craftsmanship/       # categories: [Engineering, Craftsmanship]
│   ├── Engineering/Mindset/             # categories: [Engineering, Mindset] (자작 에세이)
│   ├── Career/Roadmap/          # categories: [Career, Roadmap]
│   ├── Language/English/        # categories: [Language, English]
│   ├── Retrospec/               # categories: Retrospec (yearly retrospectives)
│   ├── BookLog/                 # categories: BookLog (reading notes)
│   ├── Articles/                # external article analyses (nested sub-categories)
│   │   ├── AI-Engineering/          # categories: [Articles, AI-Engineering]
│   │   ├── AI-Industry/            # categories: [Articles, AI-Industry]
│   │   ├── AI-Essays/              # categories: [Articles, AI-Essays]
│   │   ├── Security/               # categories: [Articles, Security]
│   │   ├── Engineering-Culture/    # categories: [Articles, Engineering-Culture]
│   │   ├── Career-Life/            # categories: [Articles, Career-Life]
│   │   ├── Systems-Programming/    # categories: [Articles, Systems-Programming]
│   │   ├── ML-Theory/              # categories: [Articles, ML-Theory]
│   │   └── Fintech/                # categories: [Articles, Fintech]
│   └── (root)                   # Posts without categories
├── assets/                  # Static files
│   ├── css/style.css        # Main stylesheet
│   ├── js/
│   │   ├── search.js            # Search functionality
│   │   ├── mobile-menu.js       # Mobile hamburger menu
│   │   ├── toc.js               # Table of contents
│   │   ├── category-tree.js     # Collapsible category tree
│   │   └── mermaid-pele.js      # Mermaid-syntax diagrams via Pele (theme-aware, zoom + ⛶ fullscreen)
│   └── images/              # Images and logos
├── pages/                   # Fixed pages
│   ├── cv.md                # Curriculum Vitae
│   ├── tags.md              # All tags listing
│   ├── categories.md        # All categories listing
│   └── series.md            # All series listing
├── index.html               # Home page (recent posts + quick links)
├── search.json              # Search index source
├── Makefile / serve.sh      # Local dev helpers
├── Gemfile / Gemfile.lock   # Ruby dependencies
├── CNAME                    # Custom domain (wiki.orchwang.dev)
├── README.md                # Setup and usage
├── MERMAID_USAGE.md         # Mermaid diagram authoring guide
└── .github/workflows/       # GitHub Pages build/deploy (jekyll.yml)
```

**Important Notes on Post Organization:**

- **Category Directories**: Posts are organized into directories based on their categories
- **Single Category**: `categories: Retrospec` → `_posts/Retrospec/`
- **Multiple Categories**: `categories: [Technology, Python]` → `_posts/Technology/Python/`
- **No Categories**: Posts without categories can stay in `_posts/` root
- **URL Structure**: URLs remain unchanged (`/:year/:month/:day/:title.html`) regardless of directory location
- **Jekyll Compatibility**: Jekyll natively supports subdirectories in `_posts/`

---

## Existing Content & Post Types

The `_posts/` directory currently holds **450 published posts**. They fall into a few recurring types — use these as references when writing new content.

### Curriculum / Roadmap Posts

**Examples:** `Career/Roadmap/2025-10-12-python-engineer-job-description.md`, `Technology/Python/2025-10-12-python-advanced-competency-curriculum.md`, `Technology/PostgreSQL/2025-10-28-postgresql-essential-curriculum.md`

**Purpose:** High-level learning trackers / curricula for a skill area.

- Checkbox tracking (`[x]` done, `[ ]` pending) where progress matters
- Links from each completed item to its detailed post
- Related skills grouped under clear topic headings

### Technical Deep-Dive Posts

**Examples:** `Technology/Python/2025-10-22-python-gil.md`, `Technology/Python/2025-10-19-python-memory-structure-and-object-model.md`, `Technology/PostgreSQL/2025-12-06-postgresql-architecture-deep-dive.md`

**Purpose:** In-depth explanation of a single concept.

**Typical structure:** Introduction (why it matters) → core concepts → runnable code examples → performance/complexity notes → summary + "다음 학습" (Next Learning). These usually belong to a `series` (e.g. `Python-Essential`, `PostgreSQL-Essential`, `Rust-Essential`).

### Retrospective Posts

**Examples:** `Retrospec/2024-01-01-2024-retrospec.md`, `Retrospec/2025-01-01-2025-retrospec.md`, `Retrospec/2026-01-01-2026-retrospec.md`

**Purpose:** Yearly reflections with book logs and learning summaries. One post per year, single `Retrospec` category.

### Book Log Posts

**Example:** `BookLog/2026-01-02-바이브-코딩-너머-개발자-생존법.md`

**Purpose:** Reading notes and takeaways from a book. Single `BookLog` category.

### Article Analysis Posts

**Example:** `Articles/AI-Industry/2026-06-19-the-founders-playbook.md`

**Purpose:** Analyse and introduce a single external article (one post per article). Nested `Articles` category — every post gets exactly one sub-category (`[Articles, <Sub>]`) and lives in the matching directory; no series, no banner. Managed by the **`article-manager` subagent**: given an article URL, it fetches the piece, classifies it into a sub-category (or recommends a new one when nothing fits), and writes a Korean analysis/intro post. Structure: 원문 정보 → TL;DR → 왜 골랐나 → 핵심 내용 → 분석과 인사이트 → 적용 포인트 → 더 읽어보기. `article-manager` writes the *prose* and leaves `<!-- ILLUSTRATION(…) -->` briefs, then hands the **visuals** off to the **`post-illustrator` subagent** (see below).

### Language Learning Posts

**Examples:** `Language/English/2026-01-03-reading-and-writing-in-english.md`, `Language/English/2026-01-03-how-to-read-technical-documentation.md`

**Purpose:** Notes on language learning (English), in the `Learning-English` series.

### Post Visuals — Illustrations & Charts (`post-illustrator`)

Not a post type, but a **visual pass** any post can receive. The **`post-illustrator` subagent**
reads a finished/drafted post and adds visual aids that earn their place:

- **Header illustration** — a hand-authored **inline SVG** at the top of the body (theme-aware via `currentColor` / `var(--…)` tokens), wrapped as `<figure class="post-figure post-figure--header">`. **On request** (opt-in, not automatic — it adds an external generation step), it can **propose an image-generation prompt** for a richer raster header (the user generates it externally, then it's wired as a **full `.post-figure` illustration** — shown whole, never a cropped banner). The prompt's **mandatory base concept** — dot/pixel-art platformer style · **Grom Hellscream** protagonist · **Orgrimmar** · Orc-tribe belligerence — and the full skeleton live in `ASSETS.md` ("Header-illustration image-generation prompt recipe"), the single source of truth shared by `post-illustrator` and `article-manager`.
- **Through-line chart** — one Mermaid diagram capturing the post's spine (the journey / causal chain / layered model), placed near the top or in a "한눈에 보기" subsection.
- **Explanatory illustrations** — inline-SVG concept drawings for the 1–3 hardest passages.
- **Architecture/structure diagrams** — Mermaid (`flowchart`, `sequenceDiagram`, `classDiagram`, `erDiagram`, `stateDiagram-v2`) for any system/flow/data-model the post describes.

It obeys `DESIGN.md` (no imagery behind reading text — figures sit on opaque `--bg-panel` panels; no hardcoded colors; readable in both themes; Mermaid diagrams take their colors from the `--pele-*` → design-token mapping, never hardcoded `style`/`classDef`). Illustrations use the `.post-figure` figure component (owned by **`design-curator`**). It is **additive** — it never rewrites prose. Invoke with "이 포스트에 삽화/도표 넣어줘", "illustrate this post", or run it as the illustration pass after `article-manager` (which leaves `<!-- ILLUSTRATION(…) -->` briefs for it to fulfil).

---

## Content Categories

Categories mirror the `_posts/` directory layout. Most posts use a **nested two-level** category (`[Top, Sub]`); some use a single top-level category. Re-use existing categories — only introduce a new one for a genuinely new theme.

### Technology (nested)

Top-level technical category, always paired with a sub-category that names the directory: `Technology/Python`, `Technology/PostgreSQL`, `Technology/Rust`. Holds curricula and deep-dive posts; most belong to a `*-Essential` series. `Technology/Projects` is the home of **personal/toy-project showcase posts** (프로젝트 소개 + 개발 여정 — e.g. Orc Camp); these use no series and follow a showcase structure (소개 → 핵심 컨셉 → 기능 → 아키텍처 → 개발 여정 → 회고) instead of the curriculum/deep-dive templates. `Technology/3D-Graphics` holds stylized 3D and real-time rendering with Blender and three.js: the `HoYo-Style-3D-Overview` series (overview curriculum + one lesson post per module M0–M13, character track and world track at equal weight). Module posts use ascending `date` times (`00:01:00` … `00:14:00`) after the curriculum, cite HoYoverse sources with labels ([공식] / [공식·보도] / [커뮤니티] / [비HoYo 공식]), and never use or link ripped game assets.

### Engineering (nested)

Top-level category for software-engineering fundamentals drawn from classic books, always paired with a sub-category that names the directory: `Engineering/OO-Design`, `Engineering/Architecture`, `Engineering/Testing-Refactoring`, `Engineering/Process`, `Engineering/Craftsmanship`. Each sub-category is a completed `*-Essential` series: a master-roadmap **curriculum** post (`banner: wartable`, 도장깨기 checkboxes) plus per-book **stage** deep-dives. Stage posts use ascending `date` times (`00:01:00`, `00:02:00`, …) so the series page lists curriculum → stage 1 → stage 2 … in order.

**Exception — `Engineering/Mindset`**: self-authored technical essays on engineering thinking and growth (문제 정의, 사고방식, Senior→Principal 전환 등). Not a book series — no `series`, no banner, no 도장깨기 checkboxes. First-person essay tone; visuals (header SVG, Mermaid, explanatory SVGs) via `post-illustrator`.

### Career → Roadmap (nested)

`[Career, Roadmap]` — job descriptions, competency maps, and learning roadmaps for an engineering track.

### Language → English (nested)

`[Language, English]` — language-learning notes (currently the `Learning-English` series).

### Retrospec (single)

`Retrospec` — yearly retrospectives. One post per year.

### BookLog (single)

`BookLog` — reading notes from books.

### Articles (nested)

`Articles` — analyses and introductions of external articles (one post per article), curated via the **`article-manager` subagent**. No series, no banner. Like `Technology`/`Engineering`, it is a **nested** category: every post is filed under exactly one sub-category and lives in the matching directory.

| Sub-category | 무엇을 담나 |
| --- | --- |
| `AI-Engineering` | AI·에이전트·코딩 에이전트를 **만들고 운영하는 실무** (아키텍처, 하니스, 컨텍스트 엔지니어링, agentic 시스템, 인프라) |
| `AI-Industry` | AI가 바꾸는 **일·커리어·산업·비즈니스** (고용, 스타트업, 해자, 엔지니어의 가치) |
| `AI-Essays` | AI 시대를 보는 **관점·담론·픽션·에세이** (본질, 사고법, 비평, 균형 감각) |
| `Security` | **보안** (인증, 사회공학, 위협 모델, 방어) |
| `Engineering-Culture` | 엔지니어링 **인물·역사·문화·다큐/인터뷰** |
| `Career-Life` | **커리어·일상·소프트 스킬** (AI와 무관한 직장/삶) |
| `Systems-Programming` | **저수준·시스템 프로그래밍** 기술 심화 (동시성·병렬성, 메모리 모델, lock-free·wait-free 자료구조, 컴파일러·런타임, 성능 엔지니어링 — C/C++/Rust 등) |
| `ML-Theory` | 딥러닝·머신러닝의 **이론·수학·기초 원리** (학습 동역학, 일반화 이론, 신경망의 수학적 해석, 표현력·수렴 분석) |
| `Fintech` | 결제망·은행 시스템·금융 기술 및 금융 인프라의 구조와 운영 |

The `article-manager` subagent files each new article into the best-fitting sub-category and, when an article clearly doesn't fit any existing one, **recommends a new sub-category** (English, hyphenated) for the user to confirm before creating it — keeping this table and the agent's taxonomy in sync.

**Adding a sub-category:** create the matching nested directory under `_posts/` (e.g. `_posts/Technology/Go/` or `_posts/Articles/Data-Engineering/`) and use the nested form (`categories: [Technology, Go]` / `categories: [Articles, Data-Engineering]`).

### Lore (nested)

`Lore` — analyses of **fictional worlds / worldbuilding** from novels and games (세계관 정리·해설). Like `Technology`/`Engineering`/`Articles`, it is a **nested** category: every post is filed under exactly one sub-category naming a single **universe**, and lives in the matching directory. Each universe is a `*-Lore` series with a `banner: wartable` **roadmap** post (도장깨기 checkboxes over 시대·종족·지리·악의 계보·핵심 사물) plus per-topic deep-dives.

| Sub-category | 무엇을 담나 |
| --- | --- |
| `Middle-earth` | 톨킨 레젠다리움 — 실마릴리온·호빗·반지의 제왕 (`Middle-earth-Lore` 시리즈) |

**Copyright:** these source novels/games are **not public domain** — never transcribe originals; analyse and explain the world's structure/meaning in your own words, quoting only briefly with attribution.

**Illustrations are a defining trait of `Lore`.** Every `Lore` post gets an atmospheric **pixel-art header illustration** proposed as an **image-generation prompt** (the user generates the raster externally; it is then wired as a full `.post-figure` header). The prompt keeps the wiki's **dot/pixel-art style** but re-casts protagonist/setting/palette/mood from the post's own world (never Grom/Orgrimmar) — see the **"Lore variant"** in `ASSETS.md` (single source of truth, with a per-world **world card**), applied by `post-illustrator` (or whoever authors the post).

**Adding a sub-category (a new world):** create `_posts/Lore/<World>/`, use `categories: [Lore, <World>]`, and add the world's **world card** to the `ASSETS.md` "Lore variant" section.

---

## Writing New Posts

### Post File Location

Posts are organized by category in directory structure:

- **No categories**: `_posts/YYYY-MM-DD-post-name.md` (root directory)
- **Single category**: `_posts/CategoryName/YYYY-MM-DD-post-name.md`
  - Example: `_posts/Retrospec/2025-10-25-my-retrospective.md`
- **Multiple categories (nested)**: `_posts/Category1/Category2/YYYY-MM-DD-post-name.md`
  - Example: `_posts/Technology/Python/2025-10-25-python-advanced.md`
  - Example: `_posts/Career/Roadmap/2025-10-25-senior-engineer.md`

**Directory Creation:**
- Always create the category directories first if they don't exist
- Use exact capitalization (Technology, Python, Career, Roadmap, Retrospec, etc.)

### Post Naming Convention

```
YYYY-MM-DD-topic-name.md
```

**Examples:**

- `_posts/Technology/Python/2025-10-15-python-decorators.md`
- `_posts/Career/Roadmap/2025-10-16-engineering-skills.md`
- `_posts/Retrospec/2025-10-17-2025-retrospective.md`

### Front Matter Template

```markdown
---
layout: post
title: "Your Post Title"
date: YYYY-MM-DD
categories: [Category1, Category2]  # or single: categories: CategoryName
tags: [tag1, tag2, tag3]
series: SeriesName  # optional
published: true
excerpt: "Brief 1-2 sentence summary for SEO and previews."
---
```

**Important Notes:**

- `layout`: Always use `post` for content posts
- `title`: Post title (use quotes if it contains special characters)
- `date`: Must be in YYYY-MM-DD format and match the filename date
  - **Always use today's actual date** (not future dates)
  - Jekyll hides future-dated posts by default
  - Example: If today is 2025-10-12, use `date: 2025-10-12`
- `categories`: Format depends on number of categories:
  - **Single category**: `categories: Retrospec` (no brackets)
  - **Multiple categories**: `categories: [Technology, Python]` (with brackets)
  - **Directory structure mirrors categories**: `[Technology, Python]` → `_posts/Technology/Python/`
  - **Omit if no categories**: Don't include the line at all
- `tags`: Use array format with square brackets `[tag1, tag2, tag3]`
- `series`: Optional field to group related posts (e.g., `series: Python-Essential`)
- `published`: Controls post visibility
  - `true` = Post appears on the site (default for all published content)
  - `false` = Draft post, hidden from builds
  - **Always include this field** when creating or updating posts
- `excerpt`: Brief 1-2 sentence summary for SEO and post previews (always include)
- `banner`: *(optional)* set `banner: wartable` on roadmap/curriculum posts to render the
  war-council header banner. See `DESIGN.md` §5 and `ASSETS.md`.
- `image`: *(optional)* per-post social/OG image path; falls back to the site default
  (Orgrimmar) when omitted.
- `presentation`: *(optional)* set `presentation: true` to add a **"▶ 발표"** button to the
  post header that plays the post as a fullscreen slide deck. See **Presentation Mode** below.

### Presentation Mode (opt-in slide deck)

Any post can offer a fullscreen slide presentation. It is **opt-in** and, by design principle,
the deck is a **separately authored edition — NOT a mirror of the reading body**. Slides are
compressed, restructured, and tuned for projection; the prose stays the prose.

Decks are authored by the **`deck-author` subagent**: point it at a post and it distils that post
into a talk; by **default it bases the deck on the given post**, but on **special request** it
honours the framing (e.g. "overview the whole curriculum series" → it reads the sibling series
posts and builds a curriculum-wide overview deck). Invoke with "이 포스트 슬라이드로 만들어줘",
"발표 슬라이드 작성/재작성", or "<커리큘럼> 전반을 오버뷰하는 슬라이드로".

**How it works:**

1. Add `presentation: true` to the front matter → a **"▶ 발표"** button appears in the post header.
2. Author the deck in the post file inside a hidden `<div class="deck-source" hidden aria-hidden="true">`
   block (place it at the **end** of the post; it never renders inline — `assets/js/presentation.js`
   reads it and plays it fullscreen). One slide = one `<section class="slide">`.
3. Write slides as plain HTML (no Markdown dependency) so layout is fully controlled. Slide
   modifier classes map to `present-slide--*` styling (e.g. `class="slide slide--title"` → centered
   title slide).

**Deck authoring helpers** (styled in `style.css`, only meaningful inside a slide):
`deck-kicker` (eyebrow label), `deck-lead` (big lead line), `deck-note` (muted footnote),
`deck-num` (stage badge), `deck-cols` + `deck-card` (column grid of cards), `deck-chips` + `deck-chip`
(tag chips), `deck-flow` (arrow-linked pipeline row), `deck-matrix` (fixed-column semantic comparison table).
Theme-aware (light + dark) via design tokens.

**Playback:** fullscreen overlay; navigate with `→`/`Space`/`PageDown` (next), `←`/`PageUp` (prev),
`Home`/`End` (first/last), `Esc` (exit); bottom control bar (◀ · counter · ▶ · ✕) + progress bar.

Reference implementation: `_posts/Technology/Data-Engineering/2026-06-25-data-engineering-essential-curriculum.md`.

### Content Structure Template

> **Note:** Do not use standalone `---` horizontal rules between sections — let headers provide separation (see "For Markdown Formatting" below). Existing posts follow this convention.

````markdown
---
layout: post
title: "Topic Name: Subtitle"
date: YYYY-MM-DD
categories: [Technology, Python]
tags: [tag1, tag2, tag3]
series: Python-Essential
published: true
excerpt: "Brief 1-2 sentence summary for SEO and previews."
---

## Topic Introduction

Brief overview of what this post covers and why it's important.

## Main Section 1

### Subsection

Content with examples...

```code
// Code examples
```

## Main Section 2

More detailed content...

## Practical Examples

### Example 1

Real-world use case...

## Summary

Key takeaways from this post.

### 다음 학습 (Next Learning)

- [Related Topic 1]
- [Related Topic 2]
- [Advanced Topic]
````

### Cross-Linking Posts

**Internal Links Format:**

```markdown
[Link Text](/YYYY/MM/DD/post-title.html)
```

**Example:**

```markdown
Learn more about [Python GIL](/2025/10/22/python-gil.html)
```

**When to Link:**

- From roadmap to detailed posts
- Between related topics
- From basic to advanced concepts
- In "Next Learning" sections

---

## AI Assistant Workflow

### When Adding New Learning Posts

1. **Create the post** with proper naming and front matter
   - Include all required fields: `layout`, `title`, `date`, `categories`, `tags`, `published`
   - Set `published: true` for posts ready to be displayed
2. **Update related roadmap** if applicable:
   ```markdown
   - [x] New Topic - [[Link to new post](/YYYY/MM/DD/new-post.html)]
   ```
3. **Update progress statistics** in roadmap
4. **Add cross-references** in related posts
5. **Verify categories and tags** are consistent

### When Updating Roadmaps

1. **Find completed items** that have associated posts
2. **Change checkbox**: `[ ]` → `[x]`
3. **Add link**: `[[Title](/YYYY/MM/DD/post.html)]`
4. **Recalculate progress**:
   ```markdown
   현재 완료한 항목: **X개**
   전체 항목: **Y개**
   진행률: **Z%**
   ```

### Maintaining Consistency

**Categories:**

- Use existing categories when possible
- New categories should be broad themes
- Avoid too many categories (keep it manageable)

**Tags:**

- Use existing tags for consistency
- Create new tags only when needed
- Use lowercase, hyphenated tags for multi-word terms (e.g., `import-system`, `coding-agent`) — matches existing posts
- Keep tags specific and meaningful
- `paper`: Articles posts whose source is an academic paper (arXiv, Hugging Face Papers, OpenReview, ACL Anthology, proceedings/journals) — placed right after `articles`; not for posts that merely cite a paper

**Formatting:**

- Use Korean for main content (target audience is Korean)
- Use English for code, technical terms, and proper nouns
- Keep code examples well-commented
- Use consistent heading hierarchy

---

## Key Features to Maintain

### 1. Quick Links (바로가기)

**Location:** Home page (index.html)
**Cards:**

- 📚 태그 (Tags)
- 🗂️ 카테고리 (Categories)
- 📖 시리즈 (Series)
- 👤 CV

**Purpose:** Fast navigation to main sections

### 2. Search Functionality

**Location:** Header on all pages
**Features:**

- Real-time client-side search
- Searches title, content, and tags
- Results with highlights
- No server required (static site)

### 3. Logo and Branding

**Logo:** `assets/images/logo/orchwang.png`
**Locations:**

- Header (all pages): 50px height
- CV page: 100px width, centered
- Favicon: Multiple sizes for browsers

**Maintain:** Consistent branding across all pages

### 4. Navigation Menu

**Order:** 홈 | 카테고리 | 태그 | 시리즈 | CV
**Keep:** Same order in header and quick links

### 5. Responsive Design

- Mobile-friendly layouts
- Logo scales down on mobile
- Navigation adapts for small screens
- Touch-friendly buttons and links

---

## Best Practices

### For Roadmap Management

1. **Start broad, get specific**: Main topics → subtopics → detailed items
2. **Link everything**: Every checked item should link to a learning post
3. **Update regularly**: Review and check off items as you learn
4. **Track progress**: Keep statistics current for motivation
5. **One roadmap per domain**: Don't mix unrelated topics

### For Technical Posts

1. **Start with why**: Explain importance before diving into details
2. **Show, don't just tell**: Include working code examples
3. **Multiple examples**: Show different use cases
4. **Explain complexity**: Include time/space complexity for algorithms
5. **Link to next steps**: Guide readers to related topics

### For Knowledge Management

1. **Write as you learn**: Don't wait until you're an expert
2. **Link related content**: Build a web of knowledge
3. **Update old posts**: Improve clarity based on new understanding
4. **Use consistent formatting**: Makes content easier to navigate
5. **Tag thoughtfully**: Makes content discoverable

### For Markdown Formatting

1. **Avoid unnecessary horizontal rules**: Do not use standalone `---` between sections
   - Section headers (##, ###) provide sufficient visual separation
   - Only use `---` in YAML front matter (required for Jekyll)
   - Exception: Use `---` only when semantically necessary for special content breaks
2. **Summary boxes**: The post summary box (`<div class="post-summary-box">`) should flow directly into the first section without a separator
3. **Section transitions**: Go directly from one section header to another without horizontal rules
4. **Visual hierarchy**: Let headers, spacing, and content structure provide visual organization
5. **Consistency**: Follow the formatting style established in existing posts (e.g., Python GIL post)

---

## Common Tasks

### Adding a New Learning Post

```bash
# Use the custom command: /add-post <title> [cat1,cat2] [tags] [date]
/add-post "Python Decorators" Technology,Python "python,decorators,advanced"
```

This creates:

- Properly named file in `_posts/`
- Correct front matter
- Basic content template

### Checking Site Locally

```bash
# Start Jekyll server
make serve

# Access at http://localhost:4000
```

### Finding Content

- **By category:** Visit `/pages/categories.html`
- **By tag:** Visit `/pages/tags.html`
- **By search:** Use search box in header

---

## Current State Summary

### Existing Content

- **450 published posts** across Articles (180), Technology (190), Engineering (35), Lore (28), Career (11), Retrospec (3), Language (2), and BookLog (1)
- Series in use (29): `Middle-earth-Lore` (28), `CS336-LLM-From-Scratch` (18), `HoYo-Style-3D-Overview` (17), `Python-Essential` (11), `Data-Engineering-Essential` (11), `Rust-Essential` (10), `Mini-GPT-From-Scratch` (9), `Logical-Thinking-and-Speaking-Essential` (9), `Agentic-Knowledge-Graph` (9), `Ontology-Essential` (9), `Process-Essential` (9), `LLM-Eval-Harness-Project` (9), `JEV-Essential` (8), `Network-Essential` (8), `Drone-Control-Essential` (8), `Spark-Essential` (8), `Lakehouse-Essential` (8), `Ray-Essential` (8), `Concurrency-Essential` (7), `Stream-Processing-Essential` (7), `Kafka-Essential` (7), `Airflow-Essential` (7), `dbt-Essential` (7), `OO-Design-Essential` (7), `Architecture-Essential` (6), `Craftsmanship-Essential` (5), `Testing-Refactoring-Essential` (5), `PostgreSQL-Essential` (3), `Learning-English` (2)
- **Engineering Essentials**: all 5 series complete (curriculum 100%) — 5 curricula + 27 stage deep-dives (32 posts) covering OO-Design, Architecture, Testing-Refactoring, Process, Craftsmanship
- **CS336 (LLM from Scratch)**: the `CS336-LLM-From-Scratch` series is complete — 1 master curriculum + 17 lecture deep-dives (18 posts under `Technology/LLM`), organized into 5 units (기초 · 아키텍처/시스템 · 스케일링/추론 · 데이터/평가 · 정렬), curriculum at 100%
- Yearly retrospectives for 2024, 2025, and 2026

### Categories

- **Technology** (nested: Python, PostgreSQL, Rust, LLM, Data-Engineering, Ontology, Projects, 3D-Graphics): curricula + deep-dives (incl. the `CS336-LLM-From-Scratch` series under `Technology/LLM`), plus personal project showcases under `Technology/Projects`
- **Engineering** (nested: OO-Design, Architecture, Testing-Refactoring, Process, Craftsmanship, Mindset): classic-book curricula + per-book stage deep-dives, plus self-authored engineering essays under `Engineering/Mindset`
- **Career → Roadmap**: roadmaps and competency maps
- **Language → English**: language-learning notes
- **Retrospec**: yearly retrospectives
- **BookLog**: book reading notes
- **Articles** (nested: AI-Engineering, AI-Industry, AI-Essays, Security, Engineering-Culture, Career-Life, Systems-Programming, ML-Theory, Fintech): external article analyses (one post per article, via `article-manager`)

### Tags in Use (most common)

- `python`, `rust`, `engineering`, `curriculum`, `retrospec`, `postgresql`, `booklog`, `articles`, `video`
- `design-patterns`, `architecture`, `tdd`, `refactoring`, `ddd`, `oop`, `agile`, `craftsmanship`
- `memory`, `setup`, `english`, `career`, `concurrency`, `gil`, `asyncio`, `profiling`, `ownership`

### Site Features

- ✅ Category pages with auto-generation (nested category support)
- ✅ Tag pages with auto-generation
- ✅ Series pages with auto-generation
- ✅ Client-side search
- ✅ CV/portfolio page with auto-calculated career duration
- ✅ Mermaid diagram rendering (theme-aware, zoomable)
- ✅ Logo and favicon
- ✅ Responsive design
- ✅ Quick links on home page
- ✅ Knowledge Graph (`/pages/graph.html`): d3-force + Canvas 2D force-directed map of every internal post link; 3 typed edge layers (link / series / tag similarity), infographic stats band + side panel; built-time link extraction in `_plugins/graph_links.rb`, data emitted via `graph.json`. Companion to the World Map globe (territory vs connection metaphor)

---

## Guidelines for AI Assistants

### Do's

- ✅ Update roadmap checkboxes when completing topics
- ✅ Cross-link related posts
- ✅ Keep progress statistics current
- ✅ Use consistent categories and tags
- ✅ Always include `published: true` in post front matter
- ✅ Write clear, educational content
- ✅ Include practical code examples
- ✅ Add "Next Learning" sections
- ✅ Maintain responsive design
- ✅ Follow established naming conventions

### Don'ts

- ❌ Create new top-level categories unnecessarily (re-use Technology / Career / Language / Retrospec / BookLog)
- ❌ Skip front matter in posts
- ❌ Break existing links when renaming
- ❌ Use spaces in category or series names (use hyphens / CamelCase)
- ❌ Put a post in a directory that doesn't match its `categories`
- ❌ Ignore cross-referencing opportunities
- ❌ Leave a related roadmap/curriculum outdated after completing its topic

---

## Project Goals

This wiki aims to be:

1. **Comprehensive**: Cover all essential topics for target skill area
2. **Interconnected**: All posts link to related content
3. **Progressive**: Clear learning path from basics to advanced
4. **Maintainable**: Easy to update and extend
5. **Motivating**: Visual progress tracking encourages continued learning

---

## Last Updated

This guide reflects the project structure as of July 2026.

**Current Status:**

- Jekyll wiki fully implemented
- Category, tag, and series systems operational (with nested category support)
- 450 published posts across Articles, Technology, Engineering, Lore, Career, Retrospec, Language, BookLog
- Engineering Essentials: 5 `*-Essential` series complete (OO-Design, Architecture, Testing-Refactoring, Process, Craftsmanship) — 32 posts, all curricula at 100%
- CS336 (LLM from Scratch): `CS336-LLM-From-Scratch` series complete — 1 curriculum + 17 lecture deep-dives (18 posts under `Technology/LLM`), curriculum at 100%
- LLM side projects (series under `Technology/LLM`, one post per stage; code and measured results live in separate public repos, and every number in a post comes from that repo's `results/`):
  - `Mini-GPT-From-Scratch`: curriculum + 8 stage posts, 24/24. Code: `hwangjongtaek/orc-mini-gpt`
  - `LLM-Eval-Harness-Project`: curriculum + 8 stage posts, 21/24. Stage 7 reports Claude's scores, labelled as such; its three checkboxes stay open until the owner scores the answers by hand. Never present model scores as human scores. Code: `hwangjongtaek/orc-llm-evaluator`
- HoYo-Style 3D: `HoYo-Style-3D-Overview` series under `Technology/3D-Graphics` — 1 overview curriculum (15 modules, M0–M13 with M6a/M6b) + 15 module lesson posts; detailed follow-up curricula (F1–F14) proposed in the curriculum
- Articles category + `article-manager` subagent: one analysis/intro post per external article (180 posts so far — AI/engineering articles plus YouTube video summaries via yt-dlp transcript extraction), now organized into 9 nested sub-categories (AI-Engineering, AI-Industry, AI-Essays, Security, Engineering-Culture, Career-Life, Systems-Programming, ML-Theory, Fintech); the subagent recommends a new sub-category when an article fits none
- Mermaid diagram rendering and zoom enabled
- Logo and branding applied
- Search functionality working
- CV page with auto-calculated career duration integrated
- Knowledge Graph page (`/pages/graph.html`) shipped — d3-force visualisation of post links with 3 typed edge layers (link / series / tag similarity) and infographic stats band; built-time link extraction in `_plugins/graph_links.rb`, data via `graph.json`. See `specs/knowledge-graph/plan.md`.

**Next Steps:**

- Continue adding learning posts
- Update roadmap/curriculum progress
- Build knowledge connections
- Maintain consistent quality

---

For questions or clarifications about this project, refer to:

- `README.md` - Setup and usage instructions
- `DESIGN.md` - **Design system contract** (Warsong Codex pixel-RPG: colors, typography,
  components, voice, anti-patterns). The authority for the look — do not undo it; reconcile.
- `ASSETS.md` - Image/asset pipeline (optimization recipes, naming, source→use map) +
  design extension cookbook (themed bands, opt-in banners, page ambient)
- `CHANGELOG.md` - Design/UI change history + key decisions and gotchas (v1.0.0, v2.0.0)
- `MERMAID_USAGE.md` - Mermaid diagram authoring guide
- Existing posts in `_posts/` - Content examples (e.g. `Technology/Python/2025-10-22-python-gil.md`)
