# Bug Audit — Claude Community Kenya (itsriober/Claude-Community-Kenya)

**Date:** 2026-08-29
**Branch audited:** `main` @ `f8185a9` ("feat(api): token-authed blog intake endpoint for agent drafts (#113)")
**Method:** live functional testing (Chromium via Playwright, plus direct `curl`/`psql` against a locally seeded copy of the app) + static code review, both to the depth of a real review pass, not a skim.
**Scope note:** audit only — nothing in this report has been fixed. Findings are ordered Critical → High → Medium → Low.

---

## Fork status — read this before triaging anything below

This checkout is a fork of `Spidey-Acer/Claude-Community-Kenya` and is **91 commits behind** its upstream default branch (fork at `f8185a9`, upstream at `37a0ebb`). That matters directly for this audit: this repo carries its own prior audit at `AUDIT.md` (dated 2026-05-12), and upstream's commit log shows several of those exact items were subsequently fixed there — e.g. `fix(api): allowlist the admin upload folder param`, `fix(lib): remove duplicate getFeaturedProjects query`, `fix(ui): swap footer emoji icons for lucide-react`, `fix(a11y): contrast and labels on new result/export surfaces`, `fix(seo): per-page metadata for pages inheriting root title`. **None of those fixes are present on this branch.** Every finding below was re-verified against the actual code in *this* checkout — several old `AUDIT.md` items are confirmed still open here (and are re-listed below with fresh reproduction), a few are confirmed genuinely fixed on this branch already (noted where relevant so they aren't double-reported), and the rest of this report is new findings from this pass. Do not assume upstream's fix history applies here — sync/rebase is a separate decision for the maintainers, out of scope for this audit.

---

## How the app was run for this audit

Next.js 16 / App Router / TypeScript strict, Prisma 7 over Postgres, NextAuth v5. No `.env.local` ships in the repo. A local Postgres 16 instance was provisioned in-container, `prisma db push` + `prisma/seed.ts` were run against it, and `npm run dev` was started with locally-generated dummy secrets (`AUTH_SECRET`, `CSRF_SECRET`, etc.) — no real Supabase/Upstash/Resend credentials were available or used, so storage uploads, production rate-limiting (Upstash) and outbound email were not exercised live; those paths were covered by static review instead. Functional testing used a Playwright-driven headless Chromium against the local dev server, plus direct `curl`/`psql` to bypass client-side gating and hit the API/DB layer directly.

---

## Critical

### 1. Unpublished (DRAFT/ARCHIVED) blog posts are publicly viewable at their slug URL
**File:** `src/lib/data.ts:282-288` (`getBlogPostBySlug`), consumed with no status check by `src/app/blog/[slug]/page.tsx` (both `generateMetadata` and the page body) and `src/app/blog/[slug]/opengraph-image.tsx`.

```ts
export async function getBlogPostBySlug(slug: string): Promise<BlogPostView | null> {
  const row = await prisma.blogPost.findUnique({ where: { slug } })
  if (!row) return null
  // Increment view count (non-blocking)
  prisma.blogPost.update({ where: { slug }, data: { views: { increment: 1 } } }).catch(() => {})
  return mapPrismaBlog(row)
}
```

Unlike the listing query `getBlogPosts()` two lines above it (`where: { status: "PUBLISHED" }`), `getBlogPostBySlug` has no status filter at all, and nothing downstream (`page.tsx`, the content renderer, the OG image route, the JSON-LD block) checks `post.status` before rendering. `generateStaticParams` only pre-renders PUBLISHED slugs, but Next's default `dynamicParams: true` means any other slug is still served on request — there is no route-level or data-level gate blocking it.

**How found:** tested live. Inserted a `DRAFT` row directly into the seeded local DB (`INSERT INTO blog_posts (... status ...) VALUES (..., 'DRAFT', ...)`, slug `secret-draft-post`) and requested it with no auth:

```
$ curl -s -o /dev/null -w "%{http_code}\n" http://localhost:3000/blog/secret-draft-post
200
$ curl -s http://localhost:3000/blog/secret-draft-post | grep -o "Secret Draft Post\|should not be public"
Secret Draft Post
should not be public
```

Full title, excerpt, and body rendered, SEO metadata and OG image generated, and the view counter incremented — all for a post an editor had explicitly left unpublished.

**Risk reasoning:** Critical. Impact is high (confidentiality bypass of the one gate the CMS provides — a DRAFT post can contain internal notes, unannounced event details, unreviewed claims, or content pending legal/factual check, and once indexed by a crawler or shared as a "preview" link it is permanently public) and likelihood is effectively certain: any slug that leaks (accidental share, server log, crawler that found it before publish, or simple guessing off a known title) works immediately with zero authentication. No privilege or timing window is required — this is a straightforward bypass of the publish workflow, exactly the class of bug that dominates severity on impact even before considering likelihood.

**Suggested fix direction:** Add the same `status: "PUBLISHED"` filter used in `getBlogPosts()` to the default `getBlogPostBySlug` query (return `null` for non-published slugs, i.e. a normal 404), and give the admin preview UI a separate, explicitly-named function (e.g. `getBlogPostBySlugForAdmin`) that skips the filter and is only ever called from an authenticated admin route.

---

## High

### 2. Join application shows "success" to the user even when the submission never reaches the server
**Files:** `src/components/terminal/application/complete.ts:79-99` (`submitApplication`), wired from `src/components/terminal/TerminalApplication.tsx:170-178` (`handleProcessingComplete`); the CSRF-token fetch it depends on is `TerminalApplication.tsx:70-75`.

```ts
// complete.ts
export function submitApplication(responses, csrfToken): void {
  if (!csrfToken) return;                      // silently no-ops, no signal to caller
  fetch("/api/join", { ... }).catch(() => {});  // fire-and-forget, result never surfaced
}
```
```ts
// TerminalApplication.tsx
const handleProcessingComplete = useCallback(() => {
  persistApplication(state.responses);
  submitApplication(state.responses, csrfToken);
  dispatch({ type: "ADD_LINES", lines: buildCompleteLines(...) }); // unconditional success UI
  dispatch({ type: "SET_STEP", step: "complete" });
}, ...);
```

The CSRF token used to gate the actual POST is itself fetched with a swallowed `.catch(() => {})`. If that fetch is slow or fails (a real possibility on the mobile networks this community's audience is likely to use), `csrfToken` stays `""`, `submitApplication` returns immediately without ever calling `/api/join`, and the same is true if the POST itself fails or times out. In every one of those cases the UI still unconditionally renders the full "APPLICATION SUBMITTED" terminal success screen with Discord/social CTAs. `persistApplication` only writes the responses to `localStorage`, read back once just to print a "welcome back" greeting on a later visit — there is no retry and no re-POST from that stored copy.

**How found:** static read (traced the full call chain from the "complete" step handler through to the network call and its error handling). Not independently reproduced live in this pass (would require deliberately breaking the network mid-flow), but the code path is unambiguous and the failure mode is fully deterministic given a failed/slow `/api/csrf-token` or `/api/join` call.

**Risk reasoning:** High. This is the primary member-acquisition funnel for the whole site — a silent failure here means a real prospective member believes they've joined and never hears back, with the organizers never seeing the application and the user having no reason to try again. Likelihood is not rare given the explicit fire-and-forget design and the target network conditions; impact (silently losing conversions with no error surfaced anywhere, ever) is severe enough on its own to warrant High even if it were a rarer edge case.

**Suggested fix direction:** Await the `/api/join` response before transitioning to the "complete" step; on failure (or on a missing CSRF token after a short retry/timeout), show a distinct error state with a manual retry action instead of the success screen. Consider a fallback that re-POSTs the `localStorage`-persisted responses next time the app loads if no confirmation was ever received.

### 3. `/projects` silently drops every non-featured project — and there's no way to fix it from the UI
**File:** `src/lib/data.ts:290-304`, consumed by the public listing at `src/app/projects/page.tsx`.

```ts
export async function getProjects(): Promise<ProjectView[]> {
  const rows = await prisma.project.findMany({ where: { featured: true }, orderBy: { createdAt: "desc" } })
  return rows.map(mapPrismaProject)
}

export async function getFeaturedProjects(): Promise<ProjectView[]> {
  const rows = await prisma.project.findMany({ where: { featured: true }, orderBy: { createdAt: "desc" } })
  return rows.map(mapPrismaProject)
}
```

The two functions are byte-for-byte identical, and — critically — `getProjects()`, the function backing the *general* "browse all projects" page, filters `featured: true`, which is `false` by default on the `Project` model. Any project not explicitly marked featured is invisible on the one page whose entire purpose is to showcase the community's projects, with no pagination control, no "show more," and no on-page indication that anything is being filtered out — it just looks like there aren't more projects. There is also no admin CRUD UI for the `Project` model at all (checked `src/app/admin/**` and `src/app/api/admin/**` — no `project`-named route exists), so an admin can't even toggle `featured` to work around it; a project can only become visible on `/projects` via direct DB write or a seed script.

**How found:** static read (confirmed the identical query bodies and traced `getProjects()`'s only caller). The old `AUDIT.md` in this repo already flagged the duplication as a DRY issue back in May; it undersold the actual user-facing effect — the wrong filter silently breaks the listing page itself, not just code cleanliness. Upstream (91 commits ahead) has since fixed this with `fix(lib): remove duplicate getFeaturedProjects query`; that fix has not been pulled into this branch.

**Risk reasoning:** High. Impact is a fully broken core showcase feature with zero operator-facing way to fix it short of hand-editing the database — for a community site whose main value proposition to visitors is "see what people are building," that's significant. Likelihood is effectively 100%: it reproduces for any project seeded/created with the schema default (`featured: false`), which is exactly what happens unless someone remembers to flip a flag nobody can flip from the UI.

**Suggested fix direction:** Delete `getFeaturedProjects` (it's dead weight — identical to `getProjects`), and make `getProjects()` query all projects unfiltered (`findMany({ orderBy: { createdAt: "desc" } })`), reserving a `featured: true` filter only for whatever component actually wants a curated homepage subset. Add basic Project CRUD to `/admin` so `featured` and other fields are operator-editable.

---

## Medium

### 4. Cron endpoint's bearer-token auth is skipped outside `NODE_ENV === "production"`
**File:** `src/app/api/cron/purge-conversations/route.ts:13`

```ts
if (process.env.NODE_ENV === "production" && auth !== `Bearer ${process.env.CRON_SECRET}`) {
  return NextResponse.json({ error: "unauthorized" }, { status: 401 });
}
```

This route only enforces its bearer-token check when `NODE_ENV` is exactly `"production"`. Its sibling `src/app/api/cron/gallery-bundles/route.ts` does this correctly (unconditionally requires `CRON_SECRET` and 500s if it's unset), which makes this one an inconsistency, not a deliberate pattern. In any deploy posture where `NODE_ENV` isn't literally `"production"` (a self-hosted or non-Vercel environment, a preview/staging deploy, or simply `CRON_SECRET` left unset so the comparison degenerates to matching the literal string `"Bearer undefined"`), the auth check is bypassed entirely.

**How found:** static read, cross-checked against the correctly-guarded sibling route in the same directory for contrast.

**Risk reasoning:** Medium. The data at risk (`OnboardingSession.conversation`, Karibu chat transcripts older than 30 days) is not highly sensitive and the action is a deletion, not a read, so this is a data-integrity/availability concern rather than a confidentiality one — capped below High. But it's a genuine unauthenticated-write path whose sibling route shows the team knows the correct pattern; likelihood depends entirely on deploy configuration, which is exactly the kind of thing that quietly drifts (a staging environment, a Vercel preview build, or CI running the app without `NODE_ENV=production` set) making this plausible rather than theoretical.

**Suggested fix direction:** Match the sibling route: unconditionally require `CRON_SECRET` to be set and compare against it, 500ing at request time (or ideally at boot) if it's missing, regardless of `NODE_ENV`.

### 5. Community upvote anti-duplication hash is spoofable via `X-Forwarded-For`, with a weak hardcoded salt fallback
**File:** `src/app/api/community/[slug]/upvote/route.ts:8,40-46`

```ts
const UPVOTE_SALT = process.env.UPVOTE_SALT ?? "cck-dev-salt"
...
const ip = request.headers.get("x-forwarded-for")?.split(",")[0]?.trim() || request.headers.get("x-real-ip") || "unknown"
const ipHash = createHash("sha256").update(ip + ":" + submission.id + ":" + UPVOTE_SALT).digest("hex")
```

`src/lib/rate-limit.ts` in this same codebase documents and prefers `x-vercel-forwarded-for` specifically because it's "set by Vercel's edge and cannot be spoofed by clients," falling back to `x-forwarded-for` only when that's absent. This route skips that trusted header entirely and reads the first entry of the client-influenceable `x-forwarded-for` list directly.

**How found:** static read, comparing this route's IP-derivation logic against the more careful pattern already established (and documented) in `src/lib/rate-limit.ts` in the same repo.

**Risk reasoning:** Medium. A user can send repeated upvote requests with a different spoofed `X-Forwarded-For` value each time, generating a distinct `ipHash` per request and defeating the one-vote-per-submitter unique constraint to inflate a community submission's public upvote count. Impact is limited to the integrity of a public ranking/leaderboard feature (no data exposure, no account compromise), and volume is bounded by the existing per-route rate limiter (~20/hr), which keeps this from being a fast, high-volume attack — hence Medium rather than High.

**Suggested fix direction:** Prefer `x-vercel-forwarded-for` first (matching `rate-limit.ts`'s own documented precedence) before falling back to `x-forwarded-for`/`x-real-ip`. Require `UPVOTE_SALT` to be set in production (fail closed) rather than falling back to the checked-in default `"cck-dev-salt"`.

### 6. `/events` full listing shows expired events as "Upcoming" indefinitely — inconsistent with the homepage
**Files:** `src/components/karibu/KaribuEvents.tsx:38,86-99` (bucketing logic) vs. `src/lib/data.ts` (`getUpcomingEvents()` / `startOfTodayEAT()`).

`data.ts`'s own inline comment on `getUpcomingEvents()` already documents the exact failure mode this introduces: "Status alone is not enough: it is set by hand in admin, so a finished event left as UPCOMING advertises itself forever" — and that function correctly filters on both `status` *and* the event date (East Africa Time). That safety net is applied only there, i.e. only on the homepage's "upcoming events" section. The full `/events` page instead calls the unfiltered `getEvents()` and `KaribuEvents.tsx` buckets client-side purely by `UPCOMING_STATUSES.includes(e.status)` / `status === "completed"` — no date comparison anywhere in that file.

**How found:** static read, following the exact bug the codebase's own comment already predicts, through to the one surface (`/events`) that doesn't apply the fix that comment describes.

**Risk reasoning:** Medium. Given the admin workflow relies on someone remembering to manually flip an event's status after it happens (which the codebase authors themselves flag as unreliable), this is a realistic, ongoing data-trust problem on the canonical "browse all events" page — a visitor sees a months-old event still listed as upcoming. It doesn't affect the homepage (already patched) and it's a display bug, not data loss, so it stays Medium rather than High.

**Suggested fix direction:** Reuse the same status-plus-date logic from `getUpcomingEvents()`/`startOfTodayEAT()` in `KaribuEvents.tsx`'s bucketing (or better, compute the bucket server-side in `getEvents()` so every consumer gets consistent buckets for free).

### 7. `KARIBU_ENABLED` does not do what its own documentation says — it only hides a popup, not the redesign
**Files:** `src/components/layout/ConditionalLayout.tsx:38-92` (`isKaribu`, line 61, computed purely from `pathname`) vs. `.env.example:38-39` ("Karibu onboarding feature flag (false = no modal, generic homepage)") and `src/app/layout.tsx:169,199` (`canaryHit`/`showKaribu`, which *do* read `KARIBU_ENABLED`).

```ts
// ConditionalLayout.tsx — isKaribu ignores the showKaribu prop entirely
const isKaribu = !legacyPrefixes.some((p) => pathname.startsWith(p));
...
{isKaribu ? <KaribuNav /> : <Navbar />}
...
{isKaribu ? <KaribuFooter /> : !isDashboard && <Footer />}
...
{showKaribu && <KaribuModal />}   // the ONLY place showKaribu (i.e. KARIBU_ENABLED) is actually used
```

`showKaribu` is computed server-side from `KARIBU_ENABLED`/`KARIBU_CANARY_PCT` and threaded all the way down into `ConditionalLayout` as a prop — but it is only ever read to decide whether to mount the `KaribuModal` onboarding popup. Whether a page gets the entire warm-light Karibu nav/footer/theme (`isKaribu`) is decided completely independently, purely by URL prefix, with `showKaribu` never consulted. This was confirmed live: with `KARIBU_ENABLED=false` set in `.env.local`, the homepage (and every other route not in the `legacyPrefixes` allowlist — About, Events, Projects, FAQ, Join, Speak, Volunteer, Team, Newsletter, Submit-Idea, Submit-Project, Gallery, …) still rendered the full Karibu chrome (`<div class="dark persona-pro ...">` with `KaribuFooter`'s `bg-footer-bg`/`text-footer-text` classes present in the served HTML, `Footer.tsx`'s classes entirely absent).

**How found:** tested live (set `KARIBU_ENABLED=false`, confirmed via `curl`/Playwright DOM inspection that the homepage rendered `KaribuFooter` markup, not the legacy `Footer`) and confirmed the root cause via static read of `ConditionalLayout.tsx`.

**Risk reasoning:** Medium. There's no evidence this is actively causing harm today — a comment in the same file ("Karibu (warm-light) is the default identity... routes still on Terminal Noir chrome are listed here and removed as they get converted") suggests the team has in fact settled on Karibu as permanent, which would make this arguably intentional at the architecture level. The bug is that the operational kill-switch the team's own `.env.example` still documents ("false = ... generic homepage") doesn't work, and nobody appears to have caught that the flag's scope silently narrowed to "just the modal" as the migration progressed. If the Karibu chrome ever needs to be rolled back quickly (a bad deploy, a broken page), the documented lever to do that doesn't exist — that's a real operational risk even though it isn't visibly broken for end users right now.

**Suggested fix direction:** Either (a) delete the stale "generic homepage" language from `.env.example` and accept `KARIBU_ENABLED` now only gates the modal, or (b) if a true redesign kill-switch is still wanted, gate `isKaribu` itself on the flag (in addition to the path allowlist) so `KARIBU_ENABLED=false` genuinely reverts to the legacy chrome everywhere.

### 8. Newsletter signup is unreachable from the site's actual default chrome (`KaribuFooter`) on ~15 of ~20 public routes
**File:** `src/components/karibu/KaribuFooter.tsx` (entire file — no `email`, `newsletter`, or `Subscribe` anywhere in it), contrasted with `src/components/layout/Footer.tsx:15-19,41-46,108-146`, which does have a fully working newsletter form.

Because of the routing behavior in finding #7, `KaribuFooter` is what actually renders on the homepage and most public pages today. Unlike the legacy `Footer.tsx` (which has a working `/api/newsletter`-backed subscribe form with CSRF handling, loading state, and inline success/error messaging), `KaribuFooter.tsx` has no newsletter capture at all. The only way to subscribe is to land directly on the dedicated `/newsletter` page (which renders `KaribuNewsletter`, a separate component that does have the form). Confirmed live: `curl http://localhost:3000/ | grep 'type="email"'` returns zero matches, and a Playwright DOM query for `input[type="email"]` on the rendered homepage also returns zero.

**How found:** tested live (no email input found on the rendered homepage) and confirmed via static read that `KaribuFooter.tsx` genuinely has no such form, unlike its sibling `Footer.tsx`.

**Risk reasoning:** Medium. This is a real, sitewide conversion-path gap for a community relying on a mailing list to reach members — a visitor has to already know `/newsletter` exists to subscribe from anywhere except that one page. It's not a crash or data-integrity issue, and there is a working path (the dedicated page), so it stays Medium rather than High.

**Suggested fix direction:** Port the subscribe form (or a compact variant of it) from `Footer.tsx` into `KaribuFooter.tsx`, reusing the same `/api/newsletter` + CSRF flow already proven out in `KaribuNewsletter.tsx`.

### 9. Blog view counts double-increment on every real page view
**File:** `src/lib/data.ts:282-288`, called independently by both `generateMetadata()` and the page body in `src/app/blog/[slug]/page.tsx`.

Both call sites invoke `getBlogPostBySlug(slug)`, and that function fires an unconditional, non-blocking `views: { increment: 1 }` write as a side effect of what should be a pure read (see finding #1 for the full function body). Since Next.js runs `generateMetadata` and the page component separately per request, one real visit increments `views` by 2, not 1.

**How found:** static read; this repeats an item already flagged in this repo's own `AUDIT.md` from 2026-05-12, re-confirmed still present and unfixed on this branch (91 commits behind the point where upstream may have addressed it, if it has).

**Risk reasoning:** Medium. No crash or security exposure, but every publicly displayed "views" stat on the blog is silently inflated ~2x with no way for anyone to notice without independently cross-checking, and it compounds with finding #1 (unauthenticated hits on unpublished posts also increment the counter).

**Suggested fix direction:** Split the read from the write — a read-only `getBlogPostBySlug` used by both `generateMetadata` and the page body, plus a single explicit increment call made once per request (e.g. in the page component only, or via a dedicated client-side "mark viewed" beacon that naturally dedupes on the client).

### 10. `KaribuFooter` (and every other page using the same design tokens) fails WCAG 2 AA color contrast on section headings
**Files:** `src/components/karibu/KaribuFooter.tsx:137` (`text-footer-text-faint` on `FooterColumn` headings — "Explore," "Community," "Cities," etc.), token defined at `src/app/globals.css:85,89` (`--footer-bg: #23201B`, `--footer-text-faint: #8A7F6E`).

**How found:** tested live with an automated `axe-core` (WCAG2A/AA ruleset) scan run against the rendered DOM of `/`, `/events`, `/blog`, `/join`, `/community`, and `/faq` — every one of them reported the identical `serious`-impact `color-contrast` violation on these exact footer heading nodes (6-7 nodes per page, since the footer is shared chrome). `/events` additionally flagged a second contrast failure on the `text-clay` on `bg-[#F3E3D9]` city-tag badge. Manually computed contrast for `#8A7F6E` on `#23201B` ≈ **4.12:1**; WCAG AA requires 4.5:1 for this text size/weight (11px bold, which does not qualify for the "large text" 3:1 threshold — that needs ≥18.66px bold).

**Risk reasoning:** Medium. This is a real, sitewide, WCAG-failing accessibility defect (not a one-off cosmetic nit) that affects low-vision users on effectively every page footer, verified with automated tooling rather than eyeballing — but it's a legibility issue on secondary heading labels, not a barrier to completing any task (the links themselves, on `text-footer-text-soft`, weren't flagged), so it doesn't rise to High.

**Suggested fix direction:** Lighten `--footer-text-faint` until it clears 4.5:1 against `--footer-bg` (e.g. something in the `#9C917F`+ range, verify with a contrast checker), and separately re-check the `text-clay` on `#F3E3D9` combination flagged on `/events`.

### 11. Silent CSRF-token fetch failure permanently and silently disables the submit button on most public forms
**Files (representative, same pattern repeats ~10×):** `src/components/terminal/TerminalApplication.tsx:70-75`, `src/components/layout/Footer.tsx:41-46`, `src/components/karibu/KaribuDemoRequestForm.tsx:34-39`, `src/app/events/[slug]/DemoRequestForm.tsx:21-26`, and similarly in `KaribuSpeak.tsx`, `KaribuSubmitIdea.tsx`, `KaribuSubmitProject.tsx`, `KaribuNewsletter.tsx`, `HeroEmailCapture.tsx`, `MerchWaitlistForm.tsx`.

Every one of these components does the same thing on mount:
```ts
fetch("/api/csrf-token").then(r => r.json()).then(d => setCsrfToken(d.csrfToken)).catch(() => {});
```
and gates the submit button on `disabled={isPending || !csrfToken}`, with no retry, no timeout, and no user-visible error if that fetch fails once.

**How found:** static read across the repeated pattern; the double-submit protection itself (`isPending`/`useTransition`) was verified sound everywhere it was checked, so this is specifically about the *token-fetch* failure path, not the submit-guard logic.

**Risk reasoning:** Medium. If `/api/csrf-token` hiccups once on page load (a cold start, a transient network blip, rate limiting), the form is left permanently, silently unusable with the submit button simply disabled and no explanation — the only recovery is a full page reload the user is never prompted to try. This affects essentially every lead-generation and content-submission form on the site (join, speak, volunteer, submit-idea, submit-project, newsletter, demo requests, merch waitlist), which is broad reach, but the actual failure trigger (a single failed fetch to a same-origin, low-latency internal endpoint) is a low-probability event in practice — that likelihood keeps it at Medium rather than High despite the wide blast radius.

**Suggested fix direction:** Retry the CSRF-token fetch with backoff on failure, and/or surface a visible inline message ("Couldn't prepare the form — reload the page") when `csrfToken` fails to populate after a reasonable timeout, instead of a silently-disabled button.

### 12. `DemoRequest.eventId` has no foreign-key relation — deleting an event orphans its demo requests
**File:** `prisma/schema.prisma` (`DemoRequest` model — `eventId` declared as a bare `String` with only `@@index([eventId, status])`, no `@relation`), contrasted with `MeetupPhoto.eventId`, which correctly declares `event Event @relation(fields: [eventId], references: [id], onDelete: SetNull)` in the same schema file.

**How found:** static read of `prisma/schema.prisma`, cross-referenced against the admin event-delete route `src/app/api/admin/events/[id]/route.ts` (DELETE handler) to confirm nothing in application code compensates for the missing DB-level constraint.

**Risk reasoning:** Medium. This is a straightforward re-confirmation of an item already flagged in this repo's own `AUDIT.md`, still open on this branch. No code currently joins `DemoRequest` back to `Event`, so there's no live crash today, but it's a genuine referential-integrity gap: nothing in the DB or the API layer stops an admin from deleting an `Event` that has associated `DemoRequest` rows, silently leaving them pointing at nothing, unrecoverable and permanently orphaned once the event is gone.

**Suggested fix direction:** Add `event Event @relation(fields: [eventId], references: [id], onDelete: Cascade)` (or `SetNull`, matching `MeetupPhoto`'s pattern, if orphaned-but-visible demo requests are preferred to deletion) to `DemoRequest`, then run a migration.

---

## Low

### 13. Blog markdown link renderer doesn't validate URL scheme — stored `javascript:` XSS via a trusted-publish path
**File:** `src/app/blog/[slug]/BlogPostContent.tsx:86-103` (inline markdown link parsing puts the captured URL straight into `href` with no scheme check).

```jsx
} else if (first.type === "link") {
  parts.push(<a key={...} href={first.match[2]} target="_blank" rel="noopener noreferrer">{first.match[1]}</a>)
```

Text content itself is safe (React auto-escapes JSX children; no `dangerouslySetInnerHTML` is used for blog body content anywhere in the render chain — only for JSON-LD, via the safe `serializeJsonLd` helper). But the link target bypasses `sanitizeUrl()` from `src/lib/input-sanitization.ts`, which exists elsewhere in the codebase for exactly this purpose and simply isn't applied here.

**How found:** static read.

**Risk reasoning:** Low. A markdown link like `[Click here](javascript:alert(document.cookie))` in blog content would execute script in a visitor's browser on click — real stored XSS in principle — but reaching it requires either a trusted admin/editor to author it directly (self-XSS, minimal value to an attacker) or smuggling it through the new token-authed `/api/blog` intake endpoint into a DRAFT that a human later approves via `/admin/blog` without noticing the link target, which is a narrow, human-in-the-loop path.

**Suggested fix direction:** Run the parsed link URL through the existing `sanitizeUrl()` (or an explicit `http(s):`/`mailto:` allowlist) before using it as `href`.

### 14. Admin upload endpoint's `folder` form field is still unvalidated
**Files:** `src/app/api/admin/upload/route.ts:18,48`, `src/lib/supabase.ts:14-20`.

```ts
const folder = (formData.get("folder") as string) || "events"
// ... later: path = `${folder}/${Date.now()}-${fileName}` in the storage helper
```

Only the filename is sanitized; `folder` has no allowlist and flows straight into the storage object key. This repeats an item from this repo's own `AUDIT.md`; upstream's commit log shows a fix for it (`fix(api): allowlist the admin upload folder param`) that has not reached this branch (`git log` on this file shows no change since it was originally added).

**How found:** static read, confirmed against `git log -- src/app/api/admin/upload/route.ts`.

**Risk reasoning:** Low. Not classic path traversal — Supabase Storage keys are flat object keys, `../` doesn't escape the bucket — and reaching this route already requires an authenticated ADMIN/SUPER_ADMIN account (checked in `src/lib/rbac.ts`), both of which already hold broad photo/team upload permissions. The practical effect is limited to writing into an unintended logical folder prefix within the same bucket, a real but low-impact input-validation gap given the access level already required.

**Suggested fix direction:** Allowlist `folder` against the known set (`events`, `blog`, `team`, `community`, etc.), defaulting to `"events"` for anything else.

### 15. `JoinApplication` has a duplicate-submission race — no unique constraint, non-atomic check-then-insert
**File:** `src/app/api/join/route.ts:60-73`; the schema comment in `prisma/schema.prisma` on `JoinApplication` already documents this as a known TODO ("RECOMMENDED: add `@@unique([email])`... closes the concurrent-submission race window").

`findFirst({ where: { email } })` followed by a separate `create()` with no transaction and no DB-level unique constraint on `email` means two near-simultaneous submissions with the same email (a double-click, or two open tabs) can both pass the existence check before either insert lands, producing two `JoinApplication` rows.

**How found:** static read; not a new finding (the codebase already tracks it as a TODO in the schema comment), re-confirmed still unresolved on this branch.

**Risk reasoning:** Low. Worst case is a harmless duplicate application row an admin has to notice and dismiss manually — no data loss, no security exposure, and the window is narrow (requires near-simultaneous requests, not just a slow network).

**Suggested fix direction:** Add `@@unique([email])` to `JoinApplication` and handle the resulting `P2002` conflict gracefully (return the existing application status instead of erroring), removing the race entirely.

### 16. `BlogPost` has no indexes beyond its unique slug, despite being filtered/sorted on every public request
**File:** `prisma/schema.prisma` (`BlogPost` model).

`getBlogPosts()` runs `WHERE status = 'PUBLISHED' ORDER BY publishedAt DESC` on every hit to `/blog`, with no `@@index([status, publishedAt])` (or similar) to back it — Postgres will sequential-scan the table for this query as it grows. This is a re-confirmation of an item in this repo's own `AUDIT.md`, still open here.

**Risk reasoning:** Low. This produces correct results today regardless of table size — it's a performance concern, not a correctness bug, and the table is small enough right now that it's invisible in practice; flagged only because it's a real, verified, still-open gap and cheap to fix.

**Suggested fix direction:** `@@index([status, publishedAt])` on `BlogPost`, plus the `ContactMessage` indexes (`status`, `createdAt`) the old `AUDIT.md` also flagged, which are likewise still absent on this branch.

### 17. Google Analytics measurement ID is hardcoded with no environment gate — dev/local traffic pollutes the real GA property
**File:** `src/components/GoogleAnalytics.tsx:5` (`const GA_MEASUREMENT_ID = "G-R9WFNC5WQS"`), loaded unconditionally in `src/app/layout.tsx`.

**How found:** tested live (Playwright's network-failure listener caught the app attempting `https://www.googletagmanager.com/gtag/js?id=G-R9WFNC5WQS` from `npm run dev` on `localhost:3000` — blocked only by this sandbox's outbound network policy, not by any app-level guard) and confirmed via static read that the ID is a literal constant with no `NODE_ENV`/env-var check anywhere in the file or its caller.

**Risk reasoning:** Low. No security impact; the effect is that every developer running the app locally (or any staging/preview deployment) sends real pageview/event traffic tagged to the production GA4 property, quietly skewing analytics (traffic sources, page-path breakdowns, web-vitals reporting via `WebVitals.tsx`, which also forwards to the same `gtag`) with non-production noise. Purely a data-hygiene issue.

**Suggested fix direction:** Move the measurement ID to an env var (e.g. `NEXT_PUBLIC_GA_MEASUREMENT_ID`) and skip mounting `<GoogleAnalytics />` entirely when `NODE_ENV !== "production"` or the env var is unset.

### 18. `/api/contact` route and the full admin "Contact Messages" inbox exist, but no page in the app ever links to a way to use them
**Files:** `src/app/api/contact/route.ts` (fully built: CSRF, rate limiting, Zod validation, sanitization, email notification), `src/app/admin/contact/page.tsx` (a complete moderation UI for it) — but no `src/app/contact` page exists, and nothing in `Footer.tsx`/`KaribuFooter.tsx`/`Navbar.tsx`/`KaribuNav.tsx` links to `/contact` or POSTs to `/api/contact`. The footer instead surfaces a plain `mailto:`-style email address.

**How found:** static read — grepped the entire `src/` tree for any client-side caller of `/api/contact` and any route at `/contact`; found none.

**Risk reasoning:** Low. No user-facing harm — the footer's direct email address is a working alternative — but it's dead weight: a maintained backend endpoint and an entire admin inbox UI with no way for a real visitor to ever populate it, which is either an accidentally-orphaned feature (a contact page existed once and was removed) or unfinished work. Either way it's worth a maintainer decision rather than silent bit-rot.

**Suggested fix direction:** Either add a `/contact` page that uses the existing, already-hardened `/api/contact` endpoint, or remove the endpoint and the admin inbox page if the team has deliberately decided email is the only contact channel going forward.

### 19. `CLAUDE.md` documents an `/ambassador` route that doesn't exist in the codebase
**File:** `CLAUDE.md` (`Architecture` section lists `├── ambassador/  # Ambassador program`); no `src/app/ambassador` directory exists.

**How found:** tested live (`GET /ambassador` → 404) and confirmed via static read that no such route file exists and nothing in `src/` links to `/ambassador` (so this is stale documentation, not a live dead link anywhere in the actual UI).

**Risk reasoning:** Low. Zero functional impact — nothing links to the missing route, so no user ever hits the 404 through normal navigation. Flagged only because it's a real mismatch between the project's own architecture documentation and the shipped code, worth a maintainer cleanup pass.

**Suggested fix direction:** Either build the documented `/ambassador` page or remove the stale line from `CLAUDE.md`'s route listing.

---

## Findings from this repo's own `AUDIT.md` confirmed already FIXED on this branch (not re-reported above)

- **CSRF missing on all admin mutation routes** — fixed. Every mutating handler under `src/app/api/admin/**` checked calls `withCsrfProtection(request)` before any write.
- **`CSRF_SECRET` silently re-randomizing on cold start** — fixed. `src/lib/csrf.ts` now throws at startup in production if `CSRF_SECRET` is unset.
- **Debug `console.log` of login email / password-match result in `src/auth.ts`** — fixed. No such logging remains in the current `authorize()` implementation.

---

## Summary

| Severity | Count |
|---|---|
| Critical | 1 |
| High | 2 |
| Medium | 9 |
| Low | 7 |
| **Total** | **19** |

**Highest-risk item:** #1, unpublished blog posts (DRAFT/ARCHIVED) are fully readable by anyone who has the URL, with no authentication check anywhere in the render path — confirmed by directly inserting a draft post and fetching it over plain HTTP. It's the only finding in this pass that is both a full confidentiality bypass and trivially, deterministically reproducible with zero privileges, which is why it sits alone in Critical.
