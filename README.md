# rabbitpay-blog

Source for the RabbitPay Blog and the RabbitPay Help Center, published with Mintlify. This file explains how the blog is organised and how to publish articles. It is not rendered as a page.

## Structure

The site is served at `rabbitpay.ai/blog`. The Mintlify project has the base path `/blog` (Dashboard → Settings → Domain setup), so a file at the repository root is published under `/blog`: `index.mdx` is `/blog`, `payments-prepaid.mdx` is `/blog/payments-prepaid`, and the Help Center is under `/blog/help/`. `rabbitpay.ai` itself is the main website, which forwards `/blog`, `/blog/*`, `/_mintlify/*` and `/mintlify-assets/*` to `rabbitpay-aa931d6f.mintlify.site`.

| URL | File | Purpose |
| --- | --- | --- |
| `/blog` | `index.mdx` | Blog home: category links and the eight category cards |
| `/blog/checkout-optimization` | `checkout-optimization.mdx` | Category 01: Checkout Experience & Optimization |
| `/blog/cod-rto-verification` | `cod-rto-verification.mdx` | Category 02: COD, RTO & Order Verification |
| `/blog/payments-prepaid` | `payments-prepaid.mdx` | Category 03: Payments & Prepaid Growth |
| `/blog/conversion-growth` | `conversion-growth.mdx` | Category 04: Conversion Rate & Sales Growth |
| `/blog/shopify-optimization` | `shopify-optimization.mdx` | Category 05: Shopify Store Optimization |
| `/blog/customer-experience` | `customer-experience.mdx` | Category 06: Ecommerce Customer Experience |
| `/blog/technology-security` | `technology-security.mdx` | Category 07: Ecommerce Technology & Security |
| `/blog/solutions-comparisons` | `solutions-comparisons.mdx` | Category 08: Ecommerce Solutions & Comparisons |
| `/blog/<article-slug>` | `<article-slug>.mdx` | One article |

Shared pieces, imported as MDX snippets so they are in the server-rendered HTML that search engines read:

| File | Used on |
| --- | --- |
| `snippets/blog-category-nav.mdx` | Blog home and category pages: links to all eight categories |
| `snippets/blog-footer.mdx` | Blog home and category pages |
| `snippets/blog-cta.mdx` | End of every article. Only states features documented in the Help Center. |
| `templates/article-template.mdx` | Starting point for every article. `.mintignore` keeps `templates/` off the site. |

Rules that keep pages crawlable (checked against Mintlify's rendering):

- Do not use `<header>`, `<nav>` or `<footer>` tags in pages. Mintlify removes them, including their content. Use `<div>`.
- Do not define components with `export const` or import components from `.jsx` files for content that must be indexed. Mintlify renders those only in the browser. Use plain markup, Markdown, built-in components (`Steps`, `Info`, tables) or `.mdx` snippets.
- Link to other pages with plain `<a href>` or Markdown links, never `<Card href>` (see Articles section markup below).
- Write internal links without `/blog`: `/payments-prepaid`, `/help/getting-started`, `/` for the blog home. Mintlify adds the base path. A link written as `/blog/...` would publish as `/blog/blog/...`.
- Mintlify appends " - RabbitPay Blog" to every `title`. Keep `title` under about 45 characters so the full title stays under 60.

## Publishing an article

1. Copy `templates/article-template.mdx` to `<slug>.mdx` at the repository root. Use a short, descriptive, kebab-case slug that does not match a category slug.
2. Fill in every frontmatter field. `title`, `description`, `lastUpdatedDate` and the `structuredData` block must match what the page shows (title, dates, author, image).
3. Put images in `images/blog/<slug>/`. Every image needs descriptive alt text. Use PNG or JPG; Mintlify optimises repository images automatically.
4. In `docs.json`, add `"<slug>"` to the `pages` list of its category group, after the category's overview page. This adds it to the sidebar, the sitemap and the breadcrumb schema.
5. On the category page, add the article to an `Articles` section (create it the first time; markup below), and remove `noindex: true` from the category page's frontmatter once it lists at least one article.
6. On `index.mdx`, add the article to a `Latest articles` section under the category cards (create it with the first article; same card markup). Keep the newest first.
7. Link to two to four related articles in the body and in `Related articles`, and link back from older related articles where it fits.
8. Only describe RabbitPay features that are documented in the Help Center (`help/`) or confirmed by the product team. NDR automation, courier allocation and fraud scoring are general ecommerce topics, not RabbitPay features, unless confirmed.
9. Run `mint validate` and `mint broken-links`, and preview with `mint dev`.

### Articles section markup

Add after the `Topics in this category` section on a category page, and as `Latest articles` on `index.mdx`:

```mdx
<section aria-labelledby="articles" className="pt-12">
  <h2 id="articles" className="m-0 text-[11px] font-semibold uppercase tracking-[0.12em] text-gray-500 dark:text-gray-400">Articles</h2>

  <div className="mt-5 grid grid-cols-1 gap-x-5 gap-y-10 sm:grid-cols-2 lg:grid-cols-3">
    <a href="/article-slug" className="group block min-w-0 no-underline">
      <img src="/images/blog/article-slug/cover.png" alt="Describe what the cover image shows" className="m-0 aspect-[2/1] w-full rounded-lg object-cover" />
      <p className="m-0 mt-3 text-[11px] text-gray-500 dark:text-gray-400">Category name · <time dateTime="2027-01-15">January 15, 2027</time> · 8 min read</p>
      <h3 className="mt-2 text-[17px] font-semibold leading-snug tracking-tight text-gray-900 group-hover:text-[#196BF5] dark:text-white">Article title</h3>
      <p className="mt-1.5 text-sm leading-relaxed text-gray-500 dark:text-gray-400">One-sentence summary.</p>
    </a>
  </div>
</section>
```

Use plain `<a>` cards like this, not Mintlify's `<Card href>`: a Card renders as a script-driven `div role="link"`, which crawlers do not follow.

## SEO handled by Mintlify (no work needed)

Canonical URLs, Open Graph and Twitter cards with a generated 1200 x 630 image, `sitemap.xml`, `robots.txt`, and JSON-LD on every indexable page: `Organization` (set in `docs.json` under `seo.organization`), `WebSite`, `WebPage`, `BreadcrumbList` from the navigation, and an `Article`. The template's `structuredData` block uses `"@id": "#article"` so it adds `BlogPosting`, author, publish date and image to that same Article entity instead of creating a second one.

Pages with `noindex: true` are left out of the sitemap and search results and get no structured data.

After each deploy, check one new article in Google's Rich Results Test.
