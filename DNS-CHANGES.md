# DNS changes for zfxgames.com

Approval list for Brandon. Nothing in this file has been applied. This pull request does not add a `CNAME` file, does not change GoDaddy, and does not change GitHub Pages settings.

## Go-Live Cutover Checklist

Perform these flips only after Brandon approves DNS cutover. Until then the site stays on staging: every HTML page keeps `<meta name="robots" content="noindex">`, there is no `CNAME` file, and canonical / `og:url` / `og:image` / JSON-LD URLs stay on `https://zyxnfryx.github.io/zfxgames-site/`.

1. Remove `<meta name="robots" content="noindex">` from `index.html`, `news.html`, `ultimate-2-card-war.html`, and `double-joker-pai-gow-poker.html`. Leave `noindex` on `404.html`.
2. Flip canonical, `og:url`, `og:image`, `twitter:image`, and JSON-LD `url` / `logo` values from `https://zyxnfryx.github.io/zfxgames-site/` to `https://zfxgames.com/`. Point share images at `https://zfxgames.com/assets/og-card.png`.
3. Add a root `CNAME` file whose entire contents are `zfxgames.com`.
4. Apply the GoDaddy DNS records in this file (apex `A` / optional `AAAA`, replace the `www` `CNAME`). Keep the Google Workspace `MX` records intact. Do not edit mail `MX` or the apex Google site-verification `TXT`.

Checked 2026-12-03 at 02:33–02:38 UTC with `dig` (system resolver) and `curl`. Nameservers stay on GoDaddy: `ns75.domaincontrol.com` and `ns76.domaincontrol.com`. This is not a nameserver move.

GitHub Pages addresses below were checked the same day against the current doc:

https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site

They match that page: four `A` records and four `AAAA` records.

## Before (live today)

### zfxgames.com

```
zfxgames.com.    A     15.197.225.128
zfxgames.com.    A     3.33.251.168
zfxgames.com.    AAAA  (none)
zfxgames.com.    CNAME (none — this is the apex)
zfxgames.com.    MX    1  aspmx.l.google.com.
zfxgames.com.    MX    5  alt1.aspmx.l.google.com.
zfxgames.com.    MX    5  alt2.aspmx.l.google.com.
zfxgames.com.    MX    10 alt3.aspmx.l.google.com.
zfxgames.com.    MX    10 alt4.aspmx.l.google.com.
zfxgames.com.    TXT   "google-site-verification=Y5fT-BkhJBQHOSAP6GxFzHVSdFHwhfIMrke4icnGoXk"
zfxgames.com.    NS    ns75.domaincontrol.com.
zfxgames.com.    NS    ns76.domaincontrol.com.
zfxgames.com.    SOA   ns75.domaincontrol.com. dns.jomax.net. 2026082601 28800 7200 604800 600
```

TTL on these answers was 3600 seconds.

### www.zfxgames.com

```
www.zfxgames.com.   CNAME   zfxgames.com.
www.zfxgames.com.   AAAA    (none of its own; it follows the apex)
www.zfxgames.com.   TXT     (none of its own; the lookup follows the apex TXT)
www.zfxgames.com.   MX      (none of its own; the lookup follows the apex MX)
```

`www` is a `CNAME` to the apex, so it is not pointed at GitHub. GitHub’s docs say a `www` record that points at the apex will not enforce HTTPS cleanly. The cutover replaces this `CNAME`. It does not add a second one beside it.

### HTTP behavior

`GET` of each of these returned **302** with `Location: https://www.inag11.com`:

- `http://zfxgames.com/`
- `https://zfxgames.com/`
- `https://www.zfxgames.com/`

Following the redirect landed on `https://www.inag11.com/` (HTTP 200, Wix). That forward is what comes off.

### Mail-related records that are not present

Checked so they are not guessed later. No answers for:

- `TXT` on `_dmarc.zfxgames.com`
- `TXT` on `_domainkey.zfxgames.com`
- `TXT` on these DKIM names: `google._domainkey`, `default._domainkey`, `selector1._domainkey`, `selector2._domainkey`, `k1._domainkey`, `s1._domainkey`, `s2._domainkey`, `mail._domainkey`, `cm._domainkey`, `dkim._domainkey`, `godaddy._domainkey`, `gd._domainkey`, `pic._domainkey` (each under `zfxgames.com`)
- `TXT` on `_github-pages-challenge-zyxnfryx.zfxgames.com`
- `CAA` on `zfxgames.com`

There is **no SPF record** today. The only apex `TXT` is the Google site-verification string above. Do not rewrite that record to add SPF during this cutover. SPF, if wanted later, is a separate mail change.

No DKIM `TXT` turned up on the names above. If a selector exists that this check missed, leave it. Do not delete `TXT` records as part of pointing the web site at GitHub.

## Leave these alone

Do not edit, delete, or replace:

| Record | Current value |
| --- | --- |
| `NS` | `ns75.domaincontrol.com`, `ns76.domaincontrol.com` |
| `MX` priority 1 | `aspmx.l.google.com` |
| `MX` priority 5 | `alt1.aspmx.l.google.com` |
| `MX` priority 5 | `alt2.aspmx.l.google.com` |
| `MX` priority 10 | `alt3.aspmx.l.google.com` |
| `MX` priority 10 | `alt4.aspmx.l.google.com` |
| apex `TXT` | `google-site-verification=Y5fT-BkhJBQHOSAP6GxFzHVSdFHwhfIMrke4icnGoXk` |

These `MX` records are what serve `bz@zfxgames.com`. After the cutover, `dig zfxgames.com MX` must still show this same set.

Google Workspace mail does not use the apex `A` records. Replacing the `A` records does not move the mail, as long as the `MX` rows and the apex `TXT` above are not touched.

## Changes to approve

Do these in order. GitHub’s current docs say to claim the domain on GitHub **before** the DNS points at GitHub Pages. Pointing DNS first, with no repo claiming the domain, is how someone else can serve a site on the name.

Merging the site pull request does **not** do any step below. It only updates https://zyxnfryx.github.io/zfxgames-site/.

### 1. Optional: verify the domain in GitHub

Recommended, and it can happen before anything else.

This repo is the user site `zyxnfryx/zfxgames-site`, so verification is on the GitHub **profile**, not in the repository settings. Docs:

https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages

1. GitHub → profile photo → Settings → Pages → Add a domain.
2. Enter `zfxgames.com`.
3. GitHub shows a `TXT` host and a value. Create that `TXT` at GoDaddy. For this user account the host GitHub documents is `_github-pages-challenge-zyxnfryx.zfxgames.com`. Use the host and value GitHub displays. Do not invent the value, and do not put it on the apex.
4. This is a **new** name. It does not replace the apex `google-site-verification` `TXT` and it does not touch `MX`.
5. `dig _github-pages-challenge-zyxnfryx.zfxgames.com TXT` until the value is visible, then click Verify in GitHub.
6. Leave that challenge `TXT` in place afterwards. Removing it drops the verification.

### 2. Claim the domain in the repo

Still before the GoDaddy cutover. Docs:

https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site

1. On `zyxnfryx/zfxgames-site`, Settings → Pages → Custom domain, enter `zfxgames.com` and save.
2. Publishing is from the branch, so saving creates a commit that adds a root file named `CNAME` whose entire contents are:

   ```
   zfxgames.com
   ```

   No `https://`, no `www`, no trailing path. One line.
3. Do **not** turn on Enforce HTTPS yet. The checkbox stays off until DNS is in place, and GitHub says it can take up to 24 hours to become available.

This pull request intentionally does not add that file. Adding it is the go-live commit, after this page is the one you want on the domain.

### 3. Remove the GoDaddy forward

In GoDaddy, remove the domain forwarding that sends `zfxgames.com` and `www.zfxgames.com` to `https://www.inag11.com`.

The apex `A` records `15.197.225.128` and `3.33.251.168` are what answer for that forward today. Turning forwarding off may delete them. Either way they must not remain. Do not leave them next to the GitHub addresses, or some resolvers will still hit the forwarder.

### 4. Apex `A` records

Host `@` (the apex `zfxgames.com`). Four records, all of them:

```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

No other `A` records on `@`.

### 5. Optional apex `AAAA` records

Not required for the site to load over IPv4. Add them only if GoDaddy will store all four. There are no `AAAA` records today. Same GitHub doc, checked 2026-12-03:

```
2606:50c0:8000::153
2606:50c0:8001::153
2606:50c0:8002::153
2606:50c0:8003::153
```

Host `@`. If you add them, add all four. Do not add a partial set.

### 6. `www` `CNAME`

Replace the current `www` `CNAME` (`zfxgames.com`) with one target:

```
www.zfxgames.com.   CNAME   zyxnfryx.github.io.
```

The target is the user site, not the repository path. Do not use `zyxnfryx.github.io/zfxgames-site`. Do not point `www` at `zfxgames.com`. Do not add a wildcard such as `*.zfxgames.com`.

With the `CNAME` file containing `zfxgames.com`, GitHub redirects `www` to the apex once both records are correct.

### 7. Confirm mail did not move

Immediately after saving the zone:

```
dig zfxgames.com MX +noall +answer
dig zfxgames.com TXT +noall +answer
```

`MX` must still be the five Google hosts and priorities in the table above. The apex `TXT` must still be the `google-site-verification` value. Then send a message to `bz@zfxgames.com` from an outside mailbox and confirm it arrives.

### 8. Confirm the web cutover

DNS can take up to the remaining TTL (about an hour from the last 3600-second answer) plus resolver cache. GitHub’s doc says to allow up to 24 hours.

```
dig zfxgames.com A +noall +answer
dig zfxgames.com AAAA +noall +answer
dig www.zfxgames.com CNAME +noall +answer
```

Expect only the four GitHub `A` addresses, the four `AAAA` addresses if you added them, and `www` as a `CNAME` to `zyxnfryx.github.io`.

Then:

- `https://zfxgames.com/` serves this studio page, not a redirect to `https://www.inag11.com`.
- `https://www.zfxgames.com/` redirects to `https://zfxgames.com/`.
- `https://zyxnfryx.github.io/zfxgames-site/` still serves the same page (GitHub will usually redirect that host to the custom domain once the `CNAME` file is in place).

### 9. Enforce HTTPS

After the `dig` checks match, in the repo’s Pages settings turn on **Enforce HTTPS**. If the checkbox is disabled, wait and try again. GitHub says this can take up to 24 hours after DNS is correct. Do not turn it on before the `A` records answer with GitHub’s addresses.

### 10. Point the page’s own URLs at the domain

After HTTPS on `https://zfxgames.com/` works, update these in `index.html` from `https://zyxnfryx.github.io/zfxgames-site/` to `https://zfxgames.com/`:

- `<link rel="canonical">`
- `og:url`
- `og:image` and `twitter:image` (`/assets/og-card.png` on that host)
- the `url` and `logo` fields in the JSON-LD block

They stay on the `github.io` URL in this pull request because `zfxgames.com` still forwards to INAG. Social previews should not be sent through that forward.

## Rollback

Use this if the new site is wrong or mail looks affected. Mail should not be affected by the web records; if `MX` was edited by mistake, put the five Google `MX` rows back first.

1. In GoDaddy, remove the GitHub `A` records and, if added, the GitHub `AAAA` records.
2. Remove the `www` `CNAME` to `zyxnfryx.github.io`.
3. Turn the previous forward back on, to `https://www.inag11.com`, for both the apex and `www`. Before this change, that forward was a **302**. The apex `A` records were `15.197.225.128` and `3.33.251.168`, and `www` was a `CNAME` to `zfxgames.com`. Restoring the forward in GoDaddy’s forwarding screen should put those back. If it does not, recreate those two `A` records and the `www` `CNAME` to `zfxgames.com` by hand.
4. Confirm `MX` and the apex `google-site-verification` `TXT` still match the “Leave these alone” table. Do not delete the GitHub challenge `TXT` unless you also want to drop domain verification. It does not affect mail or the forward.
5. In the repo, Settings → Pages → Custom domain → Remove. That drops the `CNAME` file (or delete the file if it was committed by hand). The studio page remains at https://zyxnfryx.github.io/zfxgames-site/.
6. Check the rollback:

   ```
   dig zfxgames.com A +noall +answer
   dig zfxgames.com MX +noall +answer
   dig www.zfxgames.com CNAME +noall +answer
   ```

   `GET https://zfxgames.com/` should again be a 302 to `https://www.inag11.com`. `MX` should still be the five Google hosts.
