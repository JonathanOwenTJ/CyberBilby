---
pubDate: 2026-12-03T03:40:00+08:00
contributors:
  - jonathanowentj
title: Inspect a shared URL without exposing its query string
summary: Parse a URL locally, show its origin, and understand what the check does and does not prove.
category: tutorial
---

When a catalogue links to a shared file, the URL can contain an access token in its query string. A preview or troubleshooting log that prints the whole address can expose that token. This tutorial builds a small local inspection function that returns only the origin and rejects a few URL forms that a particular application may not want to accept.

This is a parsing and display example, not a phishing detector or an authorization system. HTTPS does not prove a site is trustworthy, and an allowed origin does not prove that a file or a redirect is safe.

## Parse before displaying

The browser's [`URL`](https://developer.mozilla.org/en-US/docs/Web/API/URL) constructor parses an absolute URL into fields; invalid input throws. Its [`origin`](https://developer.mozilla.org/en-US/docs/Web/API/URL/origin) contains the scheme, host, and non-default port, but excludes the path, query, fragment, username, and password.

```js
function inspectSharedURL(input) {
  if (typeof input !== "string") {
    return { ok: false, reason: "invalid input" };
  }

  let url;
  try {
    url = new URL(input);
  } catch {
    return { ok: false, reason: "invalid URL" };
  }

  if (url.protocol !== "https:") {
    return { ok: false, reason: "HTTPS required" };
  }
  if (url.username || url.password) {
    return { ok: false, reason: "credentials in URL" };
  }

  return { ok: true, origin: url.origin };
}
```

For example, this uses an invented query value, not a real share link:

```js
inspectSharedURL("https://resources.packscena.com/?example_token=demo#preview");
// { ok: true, origin: "https://resources.packscena.com" }

inspectSharedURL("https://trusted.example@attacker.example/file");
// { ok: false, reason: "credentials in URL" }
```

The second address is deliberately deceptive: `trusted.example` is the username, not the host. Checking the actual parsed fields is safer than treating everything before an `@` as the destination. See MDN's [`username`](https://developer.mozilla.org/en-US/docs/Web/API/URL/username) property for details.

## Use the result carefully

- Display `origin` using `textContent`, rather than inserting user input as HTML. Even an origin can reveal information in a private subdomain, so only log it when appropriate.
- This function does not fetch the URL. A destination can redirect to a different origin; an application that follows links or requests remote pages must separately enforce its own redirect and network-access policy.
- Do not use string suffixes such as `hostname.endsWith("example.com")` as a trust check: `notexample.com` matches too. If an application needs a fixed set of origins, compare complete, explicitly configured `url.origin` values after parsing, while treating DNS and redirects as separate concerns.
- Keep query strings and fragments out of public bug reports and analytics; they can contain private share codes. Redaction does not change the original link or grant access to it.
- This example accepts HTTPS URLs without userinfo. It does not establish who owns a domain, validate the linked content, or promise that a particular service is safe.

Try a valid HTTPS URL, an HTTP URL, malformed text, and a URL containing `@` in a local console before integrating this into an interface. The result is a small, testable display boundary, not a substitute for the rest of an application's security review.

*Jake Tao operates [Resource Planet](https://resources.packscena.com/), a Chinese learning-resource directory. This article was prepared with AI assistance. The example is illustrative and does not claim this function is deployed on that site.*
