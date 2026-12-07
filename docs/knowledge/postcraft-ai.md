# PostCraft AI: სესიის შეჯამება

> ჩაბარების დოკუმენტი Paperclip-ის გუნდისთვის. წყარო: ეს რეპოზიტორია, git-ის ისტორია, GitHub-ის PR-ები, Vercel და Supabase, მდგომარეობა 2026-12-07-ისთვის.
> რაც ზუსტად ვერ გადავამოწმე, აღნიშნულია, როგორც „უცნობია“. პაროლები, ტოკენები და API გასაღებები აქ შეგნებულად არ არის.

---

## 0. პროექტის ბარათი

### Repo და branch-ები
- **Repo:** `easyvibesuxui-sketch/Soc-media-tool` (GitHub, საჯარო)
- **Branch-ები:**
  - `main` — production. ყოველი push Vercel-ზე ავტომატურად ეშვება.
  - `claude/bold-galileo-8ndeui` — სამუშაო branch, რომელზეც ყველა ცვლილება გაკეთდა და შემდეგ PR-ებით `main`-ში შეერთდა. ახლა `main`-ს ემთხვევა: `3b55b5c`, დამატებული ამ დოკუმენტის commit-ით.
- **უახლესი:** `main` (`3b55b5c` — Merge PR #7). `claude/bold-galileo-8ndeui` მასზე fast-forward-ით არის განახლებული.

### Pull request-ები
ღია PR **არ არის**. ყველა შეერთებულია (merged):

| # | სათაური | მდგომარეობა |
|---|---|---|
| 1 | Supabase + Vercel setup, auth fixes, security fixes | merged |
| 2 | Use the real Google logo on the sign-in button | merged |
| 3 | Cross-browser email confirmation: show sign-in instead of error | merged |
| 4 | Tell users when they sign up with an already-registered email | merged |
| 5 | Rebuild auth flows: confirm password, forgot/reset password, resend, clear errors | merged |
| 6 | Fix password-reset loop; emailed links work in any browser | merged |
| 7 | Explain email rate limits clearly and count down the cooldown | merged |

### ცოცხალი ბმულები
- **Production (Vercel):** https://postcraft-ai-alpha.vercel.app (მთავარი)
  - ალტერნატიული მისამართი: https://postcraft-ai-easyvibesuxui-sketchs-projects.vercel.app
- **Vercel პროექტი:** `postcraft-ai`, გუნდი `easyvibesuxui-sketchs-projects`, project id `prj_89fhIIZyUVB6pxGU0cq65AbSSGgs`, ფუნქციების რეგიონი `fra1`
- **Supabase:** პროექტი `postcraft-ai`, ref `dppbsfngrlavgcbmqmgu`, ორგანიზაცია „Nathan“, რეგიონი `eu-central-1`, უფასო გეგმა
- **GitHub Pages:** არ გამოიყენება
- **Figma:** ამ პროექტში Figma-ს ფაილი ან node id არ გამოყენებულა. უცნობია, არსებობს თუ არა დიზაინი Figma-ში.

### Tech stack
- **Next.js 16** (App Router), **React 19**, **TypeScript** (strict), **Tailwind CSS 3**
- **Supabase** — auth (email/password, implicit flow) და Postgres (`users` ცხრილი)
- **AI:** Google **Gemini** (`gemini-flash-latest`) ტექსტისთვის. სათადარიგოდ Groq და HuggingFace (გასაღებები production-ში დაყენებული არ არის) და ბოლო საშუალებად Pollinations text (გასაღების გარეშე). სურათებს **Pollinations** აგენერირებს; Gemini image ფასიანია და უფასო გასაღებზე არ მუშაობს.
- **ჰოსტინგი:** Vercel. Cloudflare Workers-ის კონფიგურაცია (`wrangler.jsonc`, `open-next.config.ts`) რეპოში დარჩა, მაგრამ არ გამოიყენება.
- **იკონები:** `lucide-react@0.577.0` (v1-ზე არ განაახლოთ, იხ. §3)

### გაშვება, build, შემოწმება
```bash
npm ci
cp .env.example .env.local     # შეავსეთ საჭირო გასაღებები (მინიმუმ GEMINI_API_KEY)
npm run dev                    # http://localhost:3000
npx tsc --noEmit               # ტიპების შემოწმება
npm run lint                   # eslint (flat config)
npm run build                  # production build — ყოველთვის გაუშვით, tsc არ არის საკმარისი
npm start                      # production build-ის ლოკალური გაშვება
```
- ავტომატური ტესტები (unit/e2e) რეპოში **არ არის**. ამ სესიაში შემოწმება ხელით და Playwright-ის დროებითი სკრიპტებით გაკეთდა (ეს სკრიპტები რეპოში არ არის).
- Playwright/Chromium-ით ცოცხალი ტესტი cloud კონტეინერში: Chromium-ს უნდა მიეთითოს `--proxy-server=https=<proxy>`, რომ `localhost` proxy-ზე არ წავიდეს.
- **Deploy:** `main`-ზე push → Vercel ავტომატურად ააწყობს production-ს. ხელით გაშვება Vercel MCP-ის `create_deployment`-ით შეიძლება, `gitSource`-ით: `{type: github, org: easyvibesuxui-sketch, repo: Soc-media-tool, ref: <branch>}`.

---

## 1. მიზანი: რას ვაკეთებდით და რატომ

PostCraft AI სოციალური ქსელების პოსტების AI გენერატორია. მომხმარებელი ირჩევს პლატფორმას (9 ვარიანტი: Instagram post/story/reels, TikTok, YouTube Shorts, X, LinkedIn, Facebook post/story), წერს თემას, ტონსა და ენას (EN, KA, ES, FR, DE, RU) და იღებს 4 სურათს, caption-ს, ჰეშთეგებს და მოკლე აღწერას.

**სესიის მიზანი:** პროექტის ჩაბარება ძველი Cowork-იდან (კოდი GitHub-ზე „Add files via upload“ commit-ებით აიტვირთა), მისი შესწავლა და **სრულად სამუშაო, ცოცხალ საიტად** გადაქცევა:
1. კოდისა და ძველი დოკუმენტაციის (`CLAUDE.md`, `DECISIONS.md`, `DEPLOY.md`) შესწავლა;
2. უსაფრთხოების ხარვეზების დახურვა;
3. Supabase-ის აწყობა (ბაზა + auth);
4. ჰოსტინგზე გაშვება;
5. რეგისტრაციისა და შესვლის სრული, პროფესიონალური ფლოუ;
6. რეალური მომხმარებლის მიერ ნაპოვნი ბაგების გასწორება.

მფლობელის მოთხოვნა: **„ყველაფერი შენ გააკეთე“** — connector-ებით, MCP-ით ან Chrome extension-ით, ხელით მუშაობის მინიმიზაციით.

---

## 2. რა გაკეთდა

### ფუნქციები და ეკრანები

| სფერო | რა გაკეთდა |
|---|---|
| **უსაფრთხოება** | წაიშალა დაუცველი `/api/check-limit` (ნებისმიერს შეეძლო ნებისმიერი მომხმარებლის ლიმიტის ნახვა/განულება/გაზრდა service-role-ით). დაიხურა open redirect `?next=`-ში (`safeNext()`). |
| **Supabase** | ცალკე პროექტი `postcraft-ai` (org „Nathan“): `users` ცხრილი + RLS + რეგისტრაციის trigger + `increment_my_usage()` RPC. |
| **API guard** | `lib/api-guard.ts` მოთხოვნას ამოწმებს თავად მომხმარებლის JWT-ით (anon key + JWT, RLS მოქმედებს). AI მარშრუტებს service-role გასაღები არ სჭირდება. |
| **Hosting** | Vercel პროექტი `postcraft-ai`, `main`-ზე მიბმული (auto-deploy), რეგიონი `fra1`, Vercel Authentication მხოლოდ preview-ებზე. |
| **AI** | Gemini-ს გასაღები Vercel-ში. `callAI()`-ის ჯაჭვის ბოლოს დაემატა Pollinations text (გასაღების გარეშე). |
| **`/login`** | ჩანართები „Create account“ / „Sign in“; პაროლის გამეორება; ცოცხალი მოთხოვნები (8+, ასო, ციფრი); „Check your email“ ეკრანი Resend-ით (60 წმ ათვლა); არსებული email-ის ამოცნობა; „Forgot password?“; გასაგები შეცდომები; დაუდასტურებელი email-ისთვის Resend; შესული მომხმარებელი პირდაპირ `/tool`-ზე გადადის; `?next=` და `?mode=`. |
| **`/forgot-password`** | ბმულის მოთხოვნა ნეიტრალური ტექსტით („If an account exists…“), Resend ათვლით; `?reason=expired` შეტყობინება. |
| **`/reset-password`** | ახალი პაროლი + გამეორება + მოთხოვნები, შემდეგ `/tool`-ზე გადასვლა. სესიის გარეშე: „This link isn't valid anymore“. |
| **`/auth/callback`** | email-ის ბმულებისა და OAuth-ის მიმღები გვერდი. ელოდება `getSession()`-ს და გადაამისამართებს: recovery → `/reset-password`, სხვა → `?next`; ვადაგასული → `/auth/error` ან `/forgot-password?reason=expired`. |
| **`/auth/error`** | გასაგები ტექსტი, ბმულები „Sign in“-სა და „Forgot password“-ზე. |
| **Google ღილაკი** | Chrome-ის ხატულის ნაცვლად Google-ის ნამდვილი „G“ ლოგო; ღილაკი დამალულია, სანამ `NEXT_PUBLIC_GOOGLE_AUTH=1` არ დაყენდება. |
| **ნავიგაცია** | „Sign In“ → `/login?mode=signin`, „Try Free“ → `/login?mode=signup`. |
| **Email-ის ლიმიტი** | `over_email_send_rate_limit`-ის ორი შემთხვევა გაირჩა: per-address cooldown (ზუსტი წამები + ათვლა ღილაკზე) და საათობრივი ლიმიტი (ახსნა). |

### მნიშვნელოვანი ფაილები და საქაღალდეები
- `app/login/page.tsx`, `app/forgot-password/page.tsx`, `app/reset-password/page.tsx`, `app/auth/callback/page.tsx`, `app/auth/error/page.tsx` — auth-ის ეკრანები
- `components/auth/AuthUI.tsx` — `AuthShell`, `PasswordField`, `PasswordRules`, `Alert`, `SubmitButton`, `inputClass`
- `lib/auth.ts` — `safeNext()`, `PASSWORD_RULES`, `passwordIsValid()`, `callbackUrl()`, `friendlyAuthError()` (`retryAfter`-ით)
- `lib/supabase.ts` — `getSupabase()` (implicit flow), `createUserClient(token)`, `createAdminClient()`, `isSupabaseConfigured()`
- `lib/api-guard.ts` — `guardRequest()`, `recordUsage(guard)`
- `lib/groq.ts` — მოდელების რეესტრი, `callAI()` (retry + failover), `PLATFORM_CONFIG`, `FREE_DAILY_LIMIT = 5`
- `app/api/*` — AI მარშრუტები (`generate-image`, `-caption`, `-hashtags`, `-suggestions`, `-video`, `-blog`), `webhook/lemonsqueezy`
- `app/tool/page.tsx` — თავად პროდუქტი (4-ნაბიჯიანი wizard)
- `supabase/migrations/` — ბაზის სქემა (2 მიგრაცია)
- `.env.production` — საჯარო Supabase URL და publishable key (განზრახ commit-შია)
- `CLAUDE.md` — **პირველად ეს წაიკითხეთ**: არქიტექტურა, წესები, ცნობილი ხარვეზები
- `DECISIONS.md` — ძველი Cowork-ის გადაწყვეტილებების ისტორია; `DEPLOY.md` — ჰოსტინგის ინსტრუქცია (ძირითადად Cloudflare-ზეა, ის აღარ გამოიყენება)

### ბოლო commit-ები (`main`)
| Hash | აღწერა |
|---|---|
| `3b55b5c` | Merge PR #7 |
| `0321e5d` | Explain email rate limits clearly and count down the cooldown |
| `011a770` | Fix password-reset loop: stop double-exchanging the auth code; switch to implicit flow |
| `fdf544c` | Rebuild auth flows: confirm password, forgot/reset password, resend, clear errors |
| `6597649` | Tell users when they sign up with an already-registered email |
| `283b598` | Send cross-browser email confirmations to sign-in instead of an error |
| `263fb88` | Use the real Google logo on the sign-in button |
| `5d65f1b` | Docs: Vercel linked to GitHub, Gemini key set, Supabase URLs configured |
| `873fde3` | Use postcraft-ai-alpha.vercel.app as the canonical URL |
| `138b966` | Move Supabase to postcraft-ai project in the Nathan org |
| `ebc3bed` | Add keyless Pollinations text as last-resort AI fallback |
| `751595f` | Wire up Supabase project and fix auth flow |
| `931ce7a` | Remove unauthenticated check-limit route, close open redirect in auth callback |
| `7987c3a` | (ძველი Cowork) fix(cloudflare): allow esbuild/workerd install scripts |

---

## 3. გადაწყვეტილებები და მიზეზები

### მფლობელის წესები და პრეფერენციები
- **კომუნიკაცია ქართულად.** კოდი, ფაილები და პროდუქტის სახელები ინგლისურად.
- **„ყველაფერი შენ გააკეთე“:** მაქსიმალურად connector-ებით (Supabase, Vercel, GitHub) ან Chrome extension-ის პრომპტებით. მფლობელს მხოლოდ ის რჩება, რაც მის გარეშე შეუძლებელია (გასაღების შექმნა/ჩასმა, წაშლის დადასტურება, ვინაობის გადამოწმება).
- **პროექტები არ აურიოთ.** PostCraft-ის Supabase ცალკე პროექტია. იმავე ორგანიზაციაში არსებული **UX აუდიტის** პროექტს (`khomerik…'s Project`, ref `cncvtbhrirjwxuaixelv`) **არ შეეხოთ**. wedding პროექტი სხვა ანგარიშზეა.
- **Portfolio-ს რეპოს** (`easyvibesuxui-sketch/portfolio`) **არ შეეხოთ.** ერთხელ შეცდომით მიიწერა ამ ჩატში; ის ჩატის წვდომაში დაემატა, მაგრამ არაფერი შეცვლილა.
- **ხარისხის მოთხოვნა:** auth-ის ფლოუ უნდა იყოს სრული და პროფესიონალური (პაროლის გამეორება, forgot password, resend, გასაგები შეცდომები). „ნახევრად გაკეთებული“ არ მიიღება.
- **ვიზუალური ბაგები** უნდა გასწორდეს (მაგ. არასწორი ლოგო) და შემოწმდეს სქრინშოტით.
- **ცვლილებები:** სამუშაო branch → PR → merge `main`-ში. მფლობელმა ერთხელ მისცა ნებართვა („დამატებული და შენახულია, გაუშვი“) და მას შემდეგ ყველა PR ასე შეერთდა.

### ტექნიკური გადაწყვეტილებები
| გადაწყვეტილება | მიზეზი |
|---|---|
| **Vercel, Cloudflare-ის ნაცვლად** | Vercel connector-ს deploy შეუძლია, Cloudflare connector-ს არა. მფლობელს Vercel უკვე აქვს სხვა პროექტებისთვის. |
| **Supabase-ის ცალკე პროექტი org „Nathan“-ში** | თავიდან connector სხვა ანგარიშზე („Nathan2“) იყო და პროექტი იქ შეიქმნა (ref `xiynijihohlxqvkfzblr`). მფლობელს ის ბრაუზერში არ ჩანდა, ამიტომ connector გადაირთო და პროექტი „Nathan“-ში თავიდან შეიქმნა. ძველი ახლა გამოუყენებელია. |
| **Guard მომხმარებლის JWT-ით (service-role-ის გარეშე)** | ნაკლები საიდუმლო გასაღები. `is_paid` RLS-ით მომხმარებლისთვის read-only რჩება. ერთადერთი ჩაწერა `increment_my_usage()`-ით ხდება, რომელიც მხოლოდ საკუთარ მთვლელს ზრდის. |
| **Guard „fails closed“ production-ში** | Supabase-ის ცვლადების გარეშე AI მარშრუტები 503-ს აბრუნებს, რომ API გასაღებები ღიად არ დარჩეს (ძველი Cowork-ის წესი). |
| **Auth: PKCE-დან implicit flow-ზე** | PKCE-ის დროს email-ის ბმული მხოლოდ იმავე ბრაუზერში მუშაობდა. მფლობელმა ბმული Chrome-ის სხვა პროფილში გახსნა და ვერ შევიდა. გარდა ამისა, callback-ი კოდს **მეორედ** ცვლიდა (supabase-js ამას უკვე თავად აკეთებს), რაც password reset-ის ციკლს იწვევდა. implicit flow-ით ბმული ნებისმიერ ბრაუზერში/მოწყობილობაზე მუშაობს. |
| **callback ახლა არაფერს ცვლის** | ელოდება `getSession()`-ს. მხოლოდ ძველი email-ების `?code=`-ზე ცდის `exchangeCodeForSession`-ს, და მხოლოდ თუ სესია არ შეიქმნა. **არასოდეს დაამატოთ მეორე exchange.** |
| **`.env.production` commit-ში** | `NEXT_PUBLIC_*` build-ის დროს ჩაიწერება. URL და publishable key ისედაც საჯაროა; მონაცემებს RLS იცავს. |
| **Pollinations text — ბოლო სათადარიგო** | ტექსტი გასაღების გარეშეც მუშაობს, მაგრამ ლიმიტი IP-ზე ~1 მოთხოვნაა 15 წამში (402). production-ში Gemini აუცილებელია. |
| **Google ღილაკი დამალულია** | Google provider Supabase-ში ჩართული არ არის; ღილაკი მხოლოდ შეცდომას აჩვენებდა. |
| **პაროლის წესი კლიენტზე (8+, ასო, ციფრი)** | Supabase-ის მინიმუმი ისევ 6-ია; სერვერზე გასამკაცრებლად Auth settings-ში უნდა შეიცვალოს. |
| **სურათები თანმიმდევრულად, არა `Promise.all`-ით** | ძველი Cowork-ის წესი: Pollinations ერთდროულ მოთხოვნებს ბლოკავს. |
| **`lucide-react` 0.577.0-ზე** | v1-ში brand იკონები წაიშალა. Google-ის ლოგო ამიტომ inline SVG-ია. |

---

## 4. ტექნიკური დეტალები

### არქიტექტურა
- **ფრონტი:** Next.js App Router. auth-ის გვერდები client component-ებია; `useSearchParams` `Suspense`-ში ზის, რომ გვერდის shell prerender-დეს.
- **auth:** მთლიანად ბრაუზერში (supabase-js, სესია localStorage-ში, cookie-ები არ გამოიყენება). `/tool` client-side guard-ით ამოწმებს სესიას.
- **API:** `app/api/*` route handler-ები. ყველა AI მარშრუტი ჯერ `guardRequest(req)`-ს იძახებს (`Authorization: Bearer <access_token>`), გამონაკლისია `generate-blog` (საჯაროა crawler-ებისთვის, in-process cache + `revalidate = 86400`).
- **AI:** `callAI(modelId, opts)` → primary მოდელი, retry 429/5xx-ზე, failover სხვა provider-ზე, ბოლოს Pollinations text.

### მონაცემები (Supabase)
- ცხრილი `public.users`: `id` (uuid, PK → `auth.users`), `email`, `is_paid` (bool), `daily_count` (int), `last_reset` (date, UTC), `created_at`.
- RLS: `authenticated` კითხულობს მხოლოდ საკუთარ ჩანაწერს; კლიენტის ჩაწერა არ არის დაშვებული.
- Trigger `on_auth_user_created` → `handle_new_user()` (security definer) რეგისტრაციისას ქმნის ჩანაწერს.
- `increment_my_usage()` (security definer, `authenticated`): atomic +1, UTC დღის შეცვლისას ნულდება. Supabase advisor აქ განზრახ WARN-ს აჩვენებს.
- `increment_usage(uuid)`: მხოლოდ `service_role`-ისთვის, ახლა არ გამოიყენება.
- Supabase Auth settings: Site URL = `https://postcraft-ai-alpha.vercel.app`; Redirect URLs = `https://postcraft-ai-alpha.vercel.app/auth/callback` და `http://localhost:3000/auth/callback`.

### გარემოს ცვლადები (მხოლოდ სახელები)
- Vercel: `GEMINI_API_KEY` (sensitive; production, preview, development), `NEXT_PUBLIC_SITE_URL` = `https://postcraft-ai-alpha.vercel.app` (production).
- `.env.production` (commit-ში): `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` (publishable key).
- არ არის დაყენებული: `GROQ_API_KEY`, `HF_TOKEN`, `SUPABASE_SERVICE_ROLE_KEY`, `LEMONSQUEEZY_*`, `NEXT_PUBLIC_GOOGLE_AUTH`.

### კომპონენტები
- `components/auth/AuthUI.tsx`: `AuthShell` (ლოგო + ბარათი + Terms/Privacy), `Alert` (error/success/info), `SubmitButton`, `PasswordField` (ჩვენება/დამალვა, `aria-invalid`), `PasswordRules` (ცოცხალი checklist).
- `components/MarketingNav.tsx` (auth-ის მდგომარეობით), `components/MarketingFooter.tsx`.

### დიზაინის ტოკენები
- Tailwind `brand` ფერები: `50 #f0f4ff` … `500 #6B7FF0` … `900 #364082`; `gradient-brand`: `135deg, #6B7FF0 → #9B59F5`.
- UI-ში ძირითადად `violet-500 → fuchsia-600` გრადიენტია (ღილაკები, ლოგო), ბარათები `rounded-2xl`, ინფუთები `rounded-xl`.
- შრიფტი: `Inter` (`next/font/google`).
- ცალკე დიზაინ-სისტემა ან Figma-ს ტოკენები არ არსებობს.

### ინტეგრაციები
- **Supabase** (auth + DB), **Vercel** (hosting, GitHub-ზე მიბმული), **Google Gemini** (ტექსტი), **Pollinations** (სურათები + სათადარიგო ტექსტი + ვიდეო `video.pollinations.ai`), **LemonSqueezy** (webhook არსებობს, მაგრამ მიბმული არ არის).
- Supabase-ის email ამჟამად ჩაშენებული mailer-ით იგზავნება (`noreply@mail.app.supabase.io`).

---

## 5. რა დარჩა და ცნობილი პრობლემები

### გადაუდებელი
1. **email-ის ლიმიტი: საათში ~2 email მთელ პროექტზე** (Supabase-ის ჩაშენებული mailer). მფლობელმა ეს ბაგად დაინახა („Too many emails sent“). კოდით ეს არ სწორდება. საჭიროა **custom SMTP**. შემოთავაზებული: Gmail SMTP (`smtp.gmail.com:465`, App Password, დომენი არ სჭირდება) და Auth → Rate Limits → „emails per hour“ = 30. ინსტრუქცია და Chrome extension-ის პრომპტი მფლობელს მიეცა. **სტატუსი: უცნობია, გაკეთდა თუ არა.**
2. **სატესტო ანგარიში** `qa-reset-test@example.com` Supabase-ში დარჩა (დაბლოკილი, პაროლი შეცვლილი). connector-ით წაშლა მფლობელის დადასტურებას ელოდა და ვადა ამოეწურა. წასაშლელია Supabase → Authentication → Users-დან.

### დაუსრულებელი
3. **Google-ით შესვლა** — Google Cloud-ში OAuth client უნდა შეიქმნას, Supabase-ში provider ჩაირთოს, შემდეგ `NEXT_PUBLIC_GOOGLE_AUTH=1`. Redirect URI: `https://dppbsfngrlavgcbmqmgu.supabase.co/auth/v1/callback`.
4. **დღიური ლიმიტი მხოლოდ სურათებზე ითვლება.** `generate-caption`, `-hashtags`, `-suggestions`, `-video` `recordUsage`-ს არ იძახებენ. **მფლობელის ღია კითხვა:** რა არის ერთი „გენერაცია“ — ერთი პოსტი თუ თითოეული მოთხოვნა? ერთი პოსტი = 4 სურათი + caption + ჰეშთეგები + აღწერა.
5. **კონტაქტის ფორმა** იმიტაციაა (`setSent(true)`), არაფერს აგზავნის.
6. **Pro პაკეტი ($29)** რეკლამირებულია, მაგრამ checkout მიბმული არ არის. LemonSqueezy webhook-ში `listUsers()` მხოლოდ პირველ 50 მომხმარებელს ხედავს; ხელმოწერის შედარება constant-time არ არის.
7. **GA4 / AdSense** — script-ები დამატებული არ არის.
8. **მთავარ გვერდზე** სტატისტიკა („50k+ posts“) და შეფასებები სანიმუშოა, რეალური არ არის.
9. **სერვერზე პაროლის მინიმუმი** ისევ 6-ია (კლიენტზე 8).

### ცნობილი ტექნიკური შენიშვნები
- `npm audit` აჩვენებს 7 high-ს (`braces`, tailwindcss 3-ის build ხელსაწყოებიდან, runtime-ში არ ხვდება).
- Supabase-ის ძველი, გამოუყენებელი პროექტი `postcraft-ai` (ref `xiynijihohlxqvkfzblr`) „Nathan2“ ანგარიშზეა, მასში ერთი დაბლოკილი სატესტო მომხმარებელია. წასაშლელია მფლობელის მიერ.
- `DEPLOY.md` ძირითადად Cloudflare-ს აღწერს და Vercel-ის რეალობას ბოლომდე არ ასახავს. აქტუალური ინფორმაცია `CLAUDE.md`-შია.
- ავტომატური ტესტები რეპოში არ არის. auth-ის E2E სკრიპტები სესიის დროებით საქაღალდეში იყო და შენახული არ არის.
- `_unused-components/` .gitignore-შია. ძველ README-ში მოხსენიებულია, რეპოში არ არის.

---

## 6. ტერმინები და ბიზნეს-ლოგიკა

- **გენერაცია (generation)** — AI-ის ერთი წარმატებული მოთხოვნა, რომელიც დღიურ ლიმიტში ითვლება. ახლა მხოლოდ სურათი ითვლება (იხ. §5.4).
- **Free tier** — `FREE_DAILY_LIMIT = 5` გენერაცია დღეში (UTC დღე). ლიმიტის ამოწურვისას API 429-ს აბრუნებს, კოდი `LIMIT_REACHED`.
- **Pro / `is_paid`** — ულიმიტო გენერაცია. `is_paid` მხოლოდ სერვერმა (LemonSqueezy webhook, service-role) უნდა შეცვალოს; კლიენტს ჩაწერის უფლება არ აქვს.
- **Platform** — ერთ-ერთი 9 ფორმატიდან (`instagram_post`, `instagram_story`, `reels`, `tiktok`, `youtube_shorts`, `twitter`, `linkedin`, `facebook_post`, `facebook_story`). თითოეულს აქვს ზომები, caption-ის მაქსიმალური სიგრძე და ჰეშთეგების რაოდენობა (`PLATFORM_CONFIG`).
- **Tone** — `casual`, `professional`, `funny`, `inspirational`, `educational`.
- **Tool flow** (`/tool`): 1) პლატფორმა + თემა + ტონი + ენა → 2) 4 სურათი (ან ატვირთვა) + სურვილისამებრ ვიდეო → 3) caption + ჰეშთეგები + აღწერა („fix“ რეჟიმით) → 4) მიმოხილვა, კოპირება, ჩამოტვირთვა.
- **Guard** — სერვერული შემოწმება (`guardRequest`): JWT-ის ვერიფიკაცია + დღიური ლიმიტი. „Fails closed“: კონფიგურაციის გარეშე production-ში 503.
- **Callback** — `/auth/callback`, სადაც email-ის ბმული ან OAuth ბრუნდება. recovery ტიპი → `/reset-password`.
- **Recovery link** — პაროლის აღდგენის email-ის ბმული. implicit flow-ის გამო ნებისმიერ ბრაუზერში მუშაობს; ერთჯერადია და ვადა აქვს.
- **Email rate limit** — `over_email_send_rate_limit`: (ა) per-address cooldown (~60 წმ, „after N seconds“); (ბ) პროექტის საათობრივი ლიმიტი (ჩაშენებული mailer-ზე ~2/სთ).
- **Blog** — 6 სტატია `lib/blog.ts`-ში. ტექსტს AI პირველი მოთხოვნისას აგენერირებს და cache-ში ინახავს. საჭიროა AdSense-ისთვის.
