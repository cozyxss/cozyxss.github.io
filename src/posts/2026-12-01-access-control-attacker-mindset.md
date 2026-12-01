---
no: 8
title: "Reading Access Control Rules Like an Attacker"
summary: "A defender writes OWASP's access control principles; an attacker reads them. Putting both sides of the same rules next to each other, to close out the access control series."
series: Access Control
part: 6
date: 2026-12-01 12:02:00
tags: [access control, owasp]
---

In secure coding guides we keep reading principles like "centralize your access checks" or "deny everything by default." But for a penetration tester these aren't just defensive advice; they're also the answer to "if the developer skips this rule, how do I break in here?" The best way to defend a system is to know how to break it. I wanted to close out the access control series by putting these two views side by side.

## 1. Obscurity is not security

**Defender:** Removing a button from the HTML or showing ids in an encrypted form doesn't provide security.

**Attacker:** Anything hidden surfaces eventually. I read the HTML source and look for URLs left behind in comments. I find admin API endpoints buried inside JavaScript files. Ids that look encrypted but are really just encoded (Base64) I decode easily.

## 2. Deny access by default

**Defender:** When a new page is added, allow no one first, then open it only to authorized users.

**Attacker:** I look for the open doors where someone said "nobody will find this" or "we forgot to put a check here." An older API version might enforce the check while a freshly shipped beta forgot it. I try downgrading versions on endpoints: if v3 has the check, does v1? I change HTTP methods and see whether the system skips the control.

## 3. Use a single, central mechanism

**Defender:** All access checks should be managed from one place, not written separately on every page.

**Attacker:** I look for inconsistencies between checks. The web interface enforces it, but does the mobile API behind it? I move parameters from one place to another: if the system reads `?user_id=5` from the URL, I add `{"user_id": 1}` to the request body. Maybe it only looks at the URL.

## 4. Enforce authorization in code

**Defender:** The developer should state explicitly, in code, who can access each resource.

**Attacker:** I intercept requests in Burp and fiddle with every parameter. If there's an id in the request, I change it (classic IDOR). If there's no id at all, I try adding parameters like `username=admin` or `role=administrator` by hand. If the system expects that parameter behind the scenes but doesn't show it to me, that's a flaw.

## 5. Test thoroughly

**Defender:** Code shouldn't be checked only along the "happy path," but with vulnerability scanners and manual testing too.

**Attacker:** I test not just the paths that were tested, but the forgotten ones left in the corners. I don't just increment an id by one; I push it negative (`id=-1`), set it to zero (`id=0`). I add extensions like `.json`, `.xml`, `.bak` to the URL and watch whether the system runs through a different interpreter.

## In short

For an attacker, access control vulnerabilities are the system saying "I know who you are, but I'm not checking what you can do." Defenders write the rules; attackers look for where those rules can be bent. Security doesn't come from hiding things, but from verifying identity and authorization on every request.
