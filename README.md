# Abdulrahman AlGhoul — Personal Blog

[**🖥️ Live Site**](https://al-ghoul.github.io)

A personal blog about software development: tutorials, translated content, books, portfolio projects, and LeetCode / NeetCode 150 problem walkthroughs (brute-force → optimal solution, with Big O analysis and interactive slide examples).

![Preview Image](./preview01.png)

## Tech Stack

- [Astro](https://astro.build/) (static site generator, deployed via GitHub Pages)
- [Svelte](https://svelte.dev/) components + [Tailwind CSS](https://tailwindcss.com/)
- [Fuwari](https://github.com/saicaca/fuwari) theme (MIT) — content licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
- [Pagefind](https://pagefind.app/) for client-side search, [KaTeX](https://katex.org/) for math

## Repository Layout

```text
.
├── app/                  # Astro app (site source)
│   ├── public/           # static assets (images, videos, slide decks)
│   │   └── neet_code_150/ # interactive Manim slide decks for LeetCode posts
│   ├── scripts/          # new-post helper (npm run new-post)
│   ├── src/
│   │   ├── content/posts/ # blog posts (Markdown + frontmatter)
│   │   ├── pages/         # home, archive, projects, about, post routes
│   │   └── config.ts      # site / nav / profile config
│   └── templates/         # leetcode-post.md — template for future problem posts
├── .github/workflows/     # GitHub Pages deployment (withastro/action)
├── nix/ + flake.nix       # Nix dev environment (optional)
└── preview01.png
```

## Development

### With Nix (recommended)

```bash
cd app/
nix develop --impure   # Node.js + tooling from the flake
npm install
npm run dev
```

### Without Nix

```bash
cd app/
npm install
npm run dev
```

Build for production (includes Pagefind index generation):

```bash
npm run build    # astro build && pagefind --site dist
npm run preview  # preview the production build locally
```

Deployment is automatic: every push to `main` triggers `.github/workflows/deploy.yml`, which builds `app/` and publishes to GitHub Pages at <https://al-ghoul.github.io>.

## Writing a Post

Create a new file in `app/src/content/posts/` (or run `npm run new-post -- <filename>`), with this frontmatter:

```yaml
---
title: My First Blog Post
published: 2025-01-01
description: This is the first post of my new Astro blog.
image: ./cover.jpg
tags: [Foo, Bar]
category: Front-end
draft: false
lang: ar      # set only if the post language differs from the site language in src/config.ts
---
```

Useful conventions:

- English posts: `lang: en`; Arabic posts: `lang: ar`.
- Images referenced from `app/public/` use root-relative paths, e.g. `/posts-images/...`.
- Math is supported via KaTeX (`$...$` / `$$...$$`), and GitHub-flavored Markdown (tables, task lists, footnotes) via `remark-gfm`.

### LeetCode / NeetCode posts

Start from [`app/templates/leetcode-post.md`](app/templates/leetcode-post.md). It follows the structure used by existing walkthroughs (e.g. LeetCode 217 — Contains Duplicate): intro → problem understanding → brute force → optimal solution → complexity & trade-offs. Optional interactive Manim slide decks live in `app/public/neet_code_150/<problem>/` and are embedded with `<iframe>` roots like `/neet_code_150/...`.

---

# مدونة عبد الرحمن الغول — مدونة شخصية

[**🖥️ الموقع المباشر**](https://al-ghoul.github.io)

مدونة شخصية عن تطوير البرمجيات: شروحات تعليمية، ومحتوى مترجم، وكتب، ومشاريع-portfolio، وحلول مشاكل LeetCode / NeetCode 150 (من الحل البدائي إلى الحل الأمثل، مع تحليل Big O وأمثلة تفاعلية بالشرائح).

![صورة المعاينة](./preview01.png)

## التقنيات المستخدمة

- [Astro](https://astro.build/) (مُولّد مواقع ثابت، يُنشر عبر GitHub Pages)
- مكوّنات [Svelte](https://svelte.dev/) + [Tailwind CSS](https://tailwindcss.com/)
- قالب [Fuwari](https://github.com/saicaca/fuwari) (برخصة MIT) — المحتوى مرخّص بموجب [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
- [Pagefind](https://pagefind.app/) للبحث داخل الموقع، و[KaTeX](https://katex.org/) للرياضيات

## بنية المستودع

```text
.
├── app/                  # تطبيق Astro (مصدر الموقع)
│   ├── public/           # ملفات ثابتة (صور، فيديوهات، شرائح تفاعلية)
│   │   └── neet_code_150/ # شرائح Manim تفاعلية لمقالات LeetCode
│   ├── scripts/          # أداة إنشاء مقال جديد (npm run new-post)
│   ├── src/
│   │   ├── content/posts/ # مقالات المدونة (Markdown + frontmatter)
│   │   ├── pages/         # الصفحات: الرئيسية، الأرشيف، المشاريع، حول، المقالات
│   │   └── config.ts      # إعدادات الموقع والتنقل والملف الشخصي
│   └── templates/         # leetcode-post.md — قالب لمقالات حلول المشاكل
├── .github/workflows/     # نشر GitHub Pages (withastro/action)
├── nix/ + flake.nix       # بيئة تطوير Nix (اختياري)
└── preview01.png
```

## التطوير

### باستخدام Nix (موصى به)

```bash
cd app/
nix develop --impure   # Node.js وأدوات التطوير من flake
npm install
npm run dev
```

### بدون Nix

```bash
cd app/
npm install
npm run dev
```

بناء نسخة الإنتاج (يشمل توليد فهرس Pagefind للبحث):

```bash
npm run build    # astro build && pagefind --site dist
npm run preview  # معاينة نسخة الإنتاج محلياً
```

النشر تلقائي: كل دفعة (push) إلى فرع `main` تُشغّل `.github/workflows/deploy.yml` الذي يبني مجلد `app/` وينشره على GitHub Pages على الرابط <https://al-ghoul.github.io>.

## كتابة مقال جديد

أنشئ ملفاً جديداً في `app/src/content/posts/` (أو شغّل `npm run new-post -- <filename>`) بهذا الترويسة (frontmatter):

```yaml
---
title: أول مقال في المدونة
published: 2025-01-01
description: وصف مختصر للمقال.
image: ./cover.jpg
tags: [Foo, Bar]
category: شروحات
draft: false
lang: ar      # يُضبط فقط إذا اختلفت لغة المقال عن لغة الموقع في src/config.ts
---
```

ملاحظات مفيدة:

- المقالات بالإنجليزية: `lang: en`؛ وبالعربية: `lang: ar`.
- الصور من مجلد `app/public/` تُشار إليها بمسارات مطلقة من الجذر، مثل `/posts-images/...`.
- الرياضيات مدعومة عبر KaTeX (`$...$` / `$$...$$`)، وMarkdown بنكهة GitHub (جداول، قوائم مهام، حواشٍ سفلية) مدعوم عبر `remark-gfm`.

### مقالات LeetCode / NeetCode

ابدأ من [`app/templates/leetcode-post.md`](app/templates/leetcode-post.md). يتبع القالب البنية نفسها المستخدمة في الشروحات الحالية (مثل LeetCode 217 — Contains Duplicate): مقدمة ← فهم المشكلة ← الحل البدائي ← الحل الأمثل ← التعقيد والمقايضات. الشرائح التفاعلية (Manim) اختيارية وتُحفظ في `app/public/neet_code_150/<problem>/` وتُضمّن عبر `<iframe>` بمسارات مثل `/neet_code_150/...`.
