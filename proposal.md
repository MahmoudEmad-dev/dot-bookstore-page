# Dot Bookstore: Website Overhaul Proposal

Author: Mahmoud Emad · Group 3 · 1 January 2027

## 1. Today’s site

The old site is a set of hand-edited pages: the book list is out of date, it is slow on phones, and customers cannot order or ask to be notified. My live lab page currently shows only “Hello.”, and its Mobile audit found these three problems:

- **No page title (Accessibility and SEO):** screen reader users, visitors and search engines cannot tell what the page is about.
- **No `lang` attribute (Accessibility):** screen readers may pronounce the text incorrectly.
- **No meta description (SEO):** search engines have no summary to show to potential visitors.

## 2. Lighthouse audit

| Category | Score | Top finding | Fix |
|---|---|---|---|
| Performance | 100 | “Optimize viewport for mobile” insight (LCP 0.8 s, TBT 0 ms, CLS 0) | Add `<meta name="viewport" content="width=device-width, initial-scale=1">` |
| Accessibility | 50 | No `<title>`, no `lang` on `<html>`, no main landmark | Add a `<title>`, `<html lang="en">` and a `<main>` element |
| Best Practices | 96 | Browser errors were logged to the console | Find the failing request or script in the Console and fix it |
| SEO | 80 | No meta description and no `<title>` | Add `<meta name="description">` and a `<title>` |

![Lighthouse scores](images/Lighthouse-before.png)

## 3. Goals

- Accessibility score of 95 or higher on Mobile on every page.
- SEO score of 95 or higher on Mobile on every page.
- Performance of 90 or higher, with Largest Contentful Paint under 2.5 s, including the catalogue.

## 4. Proposed site

| Page or feature | Type | Why |
|---|---|---|
| About | Static | The content rarely changes and loads fast. |
| Searchable catalogue | Full-stack | Books and stock change often, so they belong in a database. |
| “Notify me” form | Full-stack | Requests must be validated and saved by a server. |

Online ordering can follow once the catalogue is stable.

## 5. Tools

- **Front end:** HTML, CSS and JavaScript, designed for phones first.
- **Back end:** an API built with Node.js and Express, with a PostgreSQL database.
- **Hosting:** GitHub Pages for the front end. The API and database need a separate host, because GitHub Pages only serves static files.
- **Workflow and testing:** Git, GitHub and Lighthouse.

## 6. Plan

1. **Phase 1:** a fast, accessible static site (home and About) on GitHub Pages.
2. **Phase 2:** the database, the API and the searchable catalogue.
3. **Phase 3:** the “Notify me” form connected to the API, then ordering.

## 7. How we work

- `main` always holds the working version.
- Each task gets its own short branch, such as `feature/catalogue-search`.
- Every change goes through a pull request, and at least one other developer reviews it.
- The author fixes the comments, and merges only after approval.

## 8. Risks

- **Out-of-date book data:** give the owner one simple way to update stock, and check it weekly.
- **Exposed customer details from the form:** collect only what is needed, use HTTPS, validate input and restrict database access.

## Part A answers

**1. Static site or full-stack app?**
A static site sends the same ready-made files to every visitor, while a full-stack app has a front end, an API and a database that can store and change data. The About page should be static because it rarely changes and is cheap and fast to host. The catalogue should be full-stack because customers need to search up-to-date books and stock. The “Notify me” form also needs a back end, because each request must be saved and acted on when the book returns.

**2. The three most important problems on the old site**
First, Performance is 38 and the largest content takes 7.8 s to appear, which hurts phone users, so I would resize and compress the 2.4 MB hero photo and serve it in a modern format such as WebP. Second, light grey text and covers without alt text hurt readers with low vision and screen reader users, so I would darken the text and describe each cover. Third, loading over `http://` puts visitors at risk because data can be read or changed on the way, which matters for a form, so I would enable HTTPS and redirect all HTTP traffic. The missing meta description is less urgent, but it is a quick fix.

**3. Plan and teamwork**
The team should first build the static pages, because this quickly gives customers a fast and accessible site. Second comes the catalogue with its database and API, since it solves the out-of-date book list and the form depends on its book data. Third comes the “Notify me” form, followed by ordering. Each developer works on a separate branch and opens a pull request, and a teammate reviews it before it is merged into `main`. Developers update their branches from `main` often and resolve conflicts carefully, so that nobody’s work is overwritten.
