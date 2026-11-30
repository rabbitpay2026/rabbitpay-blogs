# rabbitpay-blog

Source for the RabbitPay Blog and the RabbitPay Help Center, published with Mintlify. This file explains how the blog is organised and how to add articles. It is not rendered as a page.

## Blog structure

| URL | File | Purpose |
| --- | --- | --- |
| `/blog` | `blog.mdx` | Blog home: category tabs and the eight category cards |
| `/blog/checkout-optimization` | `blog/checkout-optimization.mdx` | Category 01: Checkout Experience & Optimization |
| `/blog/cod-rto-verification` | `blog/cod-rto-verification.mdx` | Category 02: COD, RTO & Order Verification |
| `/blog/payments-prepaid` | `blog/payments-prepaid.mdx` | Category 03: Payments & Prepaid Growth |
| `/blog/conversion-growth` | `blog/conversion-growth.mdx` | Category 04: Conversion Rate & Sales Growth |
| `/blog/shopify-optimization` | `blog/shopify-optimization.mdx` | Category 05: Shopify Store Optimization |
| `/blog/customer-experience` | `blog/customer-experience.mdx` | Category 06: Ecommerce Customer Experience |
| `/blog/technology-security` | `blog/technology-security.mdx` | Category 07: Ecommerce Technology & Security |
| `/blog/solutions-comparisons` | `blog/solutions-comparisons.mdx` | Category 08: Ecommerce Solutions & Comparisons |
| `/blog/<article-slug>` | `blog/<article-slug>.mdx` | One article |

All blog pages use `mode: "custom"` and are styled with Tailwind classes and inline styles inside the page, so nothing leaks into the Help Center (`help/`). Each page defines its own `BlogTabs` and `BlogFooter` components at the bottom of the file. When you add or rename a category, update those two components in every blog page.

Navigation (`docs.json`): the `Blog` group holds `blog` and one nested group per category. Each category group holds its overview page first, then its articles.

## Adding an article

1. Pick one primary category. Use a short, descriptive, kebab-case slug that does not match a category slug (for example `reduce-cod-rto-shopify`).
2. Create `blog/<slug>.mdx` from the article template below, inside the matching category group in the navigation.
3. Add an article card (template below) to the `Articles` grid on the category page, and remove that page's empty-state paragraph once the first card is added.
4. Optional: add the card to a "Latest articles" section on `blog.mdx`.
5. Link to two to four related articles in the body and in the `Related articles` block.
6. Only describe RabbitPay features that are verified against the product or the Help Center. Topics such as NDR automation, courier allocation or fraud scoring are general ecommerce topics, not RabbitPay features, unless confirmed.

## SEO checklist

- `title`: unique, about 50 to 60 characters, primary keyword near the start. It becomes the meta title and `og:title`.
- `description`: unique, about 140 to 160 characters. It becomes the meta description and `og:description`.
- `keywords`: three to six relevant terms.
- `og:image`: path to a 1200 x 630 image in `images/blog/`, when one exists.
- One `h1` per page (the article title in the template). Use `h2` for sections and `h3` for sub-sections; every `h2` gets an `id` so the table of contents can link to it.
- Every image needs descriptive `alt` text.
- Publication date: shown in a `time` element with an ISO `dateTime` value.
- Author: shown in the author block.
- Internal links use root-relative paths such as `/blog/payments-prepaid`, never full URLs or file extensions.
- Pages listed in the navigation are included in the generated sitemap. Add `noindex: true` to the frontmatter only for pages that should stay out of search.

## Article template

```mdx
---
title: "Primary keyword: clear, specific article title"
sidebarTitle: "Short sidebar title"
description: "One or two sentences, about 150 characters, that say what the reader will learn."
mode: "custom"
hideFooterPagination: true
keywords: ["primary keyword", "secondary keyword", "related term"]
og:image: "/images/blog/<slug>-cover.png"
---

<div className="mx-auto w-full max-w-[1200px] px-5 pb-24 md:px-6">
  <a href="/blog/<category-slug>" className="mt-10 inline-block text-[15px] font-medium text-gray-900 no-underline hover:text-[#196BF5] dark:text-white">← Category name</a>

  <header className="mt-6 max-w-3xl">
    <p className="m-0 text-[11px] font-semibold uppercase tracking-[0.12em] text-[#196BF5]">Category name · <time dateTime="2027-01-15">January 15, 2027</time></p>
    <h1 className="mt-4 text-[30px] font-bold leading-[1.12] tracking-tight text-gray-900 md:text-[40px] dark:text-white">Article title</h1>
    <p className="mt-4 text-[11px] font-semibold uppercase tracking-[0.12em] text-gray-500 dark:text-gray-400">8 min read</p>
  </header>

  <div className="mt-10 grid grid-cols-1 gap-10 border-t border-gray-200 pt-10 lg:grid-cols-[220px_minmax(0,700px)_220px] dark:border-white/10">
    <aside className="order-2 lg:order-1">
      <div className="flex items-center gap-3">
        <div className="flex h-10 w-10 items-center justify-center rounded-full bg-[#196BF5] text-xs font-bold text-white">RP</div>
        <div>
          <p className="m-0 text-sm font-semibold text-gray-900 dark:text-white">RabbitPay Team</p>
          <p className="m-0 text-xs text-gray-500 dark:text-gray-400">Category name</p>
        </div>
      </div>
    </aside>

    <article className="order-1 min-w-0 lg:order-2">
      <img src="/images/blog/<slug>-cover.png" alt="Describe what the image shows" className="w-full rounded-xl" />

      <div className="mt-7 rounded-lg border border-gray-200 bg-gray-50 px-6 py-5 dark:border-white/10 dark:bg-white/5">
        <p className="m-0 text-[11px] font-semibold uppercase tracking-[0.12em] text-[#196BF5]">Summary</p>
        <p className="mt-3 text-[15px] leading-relaxed text-gray-800 dark:text-gray-200">Two or three sentences with the answer up front.</p>
      </div>

      <p className="mt-9 text-lg leading-8 text-gray-900 dark:text-gray-100">Opening paragraph.</p>

      <h2 id="first-section" className="mt-11 text-[26px] font-bold leading-tight tracking-tight text-gray-900 dark:text-white">First section heading</h2>
      <p className="mt-4 text-base leading-7 text-gray-800 dark:text-gray-200">Body text. Link related reading with root-relative links, such as <a href="/blog/payments-prepaid" className="text-[#196BF5]">Payments & Prepaid Growth</a>.</p>
    </article>

    <aside className="order-3">
      <p className="m-0 text-[11px] font-semibold uppercase tracking-[0.12em] text-gray-500 dark:text-gray-400">On this page</p>
      <nav className="mt-4 flex flex-col gap-3 border-l border-gray-200 pl-3.5 dark:border-white/10">
        <a href="#first-section" className="text-[13px] text-gray-500 no-underline hover:text-gray-900 dark:text-gray-400 dark:hover:text-white">First section</a>
      </nav>
      <a href="https://rabbitpay.ai/" className="mt-8 flex h-11 items-center justify-center rounded bg-gray-900 text-sm font-medium text-white no-underline dark:bg-white dark:text-gray-900">Explore RabbitPay</a>
    </aside>
  </div>

  <section aria-labelledby="related" className="mt-16 border-t border-gray-200 pt-9 dark:border-white/10">
    <h2 id="related" className="m-0 text-xl font-bold tracking-tight text-gray-900 dark:text-white">Related articles</h2>
    <div className="mt-5 grid grid-cols-1 gap-x-5 gap-y-10 sm:grid-cols-2 lg:grid-cols-3">
      {/* article cards */}
    </div>
  </section>

  <BlogFooter />
</div>

{/* Copy the BlogFooter component from blog.mdx to the end of the file. */}
```

## Article card template

Paste into the `Articles` grid of the category page (and into `Related articles`). Use the category's colours from the category card on `blog.mdx`.

```mdx
<a href="/blog/<slug>" className="group block min-w-0 no-underline">
  <div className="flex aspect-[2/1] w-full flex-col justify-end overflow-hidden rounded-lg px-5 py-4" style={{ background: "#EAF1FF" }}>
    <div className="h-0.5 w-8 rounded-full" style={{ background: "#196BF5" }} />
    <p className="m-0 mt-2.5 text-[10px] font-semibold uppercase tracking-[0.14em]" style={{ color: "#196BF5" }}>Topic</p>
    <p className="m-0 mt-1.5 text-[18px] font-bold leading-tight tracking-tight" style={{ color: "#0B2A66" }}>Short cover line,<br />two lines max.</p>
  </div>
  <p className="m-0 mt-3 text-[11px] text-gray-500 dark:text-gray-400">Category name · January 2027</p>
  <h3 className="mt-2 text-[17px] font-semibold leading-snug tracking-tight text-gray-900 group-hover:text-[#196BF5] dark:text-white">Article title</h3>
  <p className="mt-1.5 text-sm leading-relaxed text-gray-500 dark:text-gray-400">One-sentence summary.</p>
</a>
```
