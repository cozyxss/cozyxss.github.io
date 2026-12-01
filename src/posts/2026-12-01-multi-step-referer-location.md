---
no: 7
title: "Multi-step Processes, Referer and Location Based Access Control"
summary: "Labs where the access check hangs on the flow of a process or on a request detail the attacker controls (the previous page, the location). In each one we find the weak link in the chain."
series: Access Control
part: 5
date: 2026-12-01 12:03:00
tags: [access control, portswigger, privilege escalation, burp]
---

What these flaws have in common: the access check is tied to something the attacker can influence. A single step in a process, a request's `Referer` header, or the user's location. In all three, we find that weak point and lean on it.

## Lab 1 — [Multi-step process with no access control on one step](https://portswigger.net/web-security/access-control/lab-multi-step-process-with-no-access-control-on-one-step)

Some actions don't happen in a single request but across several steps: make the change, go to a confirmation screen, confirm. The site usually checks these steps. But if the check is missing on even one of them, the attacker can send that step's request directly and finish the action.

First I poked around as the admin and used Burp to see how the upgrade/downgrade worked. The final confirmation request was `POST /admin-roles`, completed with `action=upgrade&confirmed=true&username=...` in the body. I held onto that request in Repeater.

![The final confirmation request: POST /admin-roles, with action=upgrade and confirmed=true in the body](/images/007/multistep-carlos.png)

Then I logged out of the admin account, logged in as wiener, did an action and grabbed wiener's session cookie. I went back to the confirmation request I'd held, swapped the cookie inside it for wiener's; now the request would look like wiener was making it. I sent it, and since the final confirmation step had no access control at all, wiener made themselves an admin.

![The same confirmation request sent with wiener's cookie, username=wiener](/images/007/multistep-wiener.png)

## Lab 2 — [Referer-based access control](https://portswigger.net/web-security/access-control/lab-referer-based-access-control)

Some sites grant access based on the `Referer` header. The logic is: "if this request came from the `/admin` page, it must be authorized." But `Referer` is a header entirely under the attacker's control, so it's not a safe thing to rely on.

In this lab I caught the upgrade request from the admin panel and saw it had `/admin` in its `Referer`. The site would say "you're not authorized" if that header didn't contain `/admin`. I sent the request to Repeater as admin, then put in wiener's cookie and sent it with the `Referer` still set to `/admin`. The site granted access, and I upgraded wiener.

## Location-based access control

Some sites restrict access based on the user's geographical location. Banking applications or media services are examples, usually because of legal or regional restrictions. These controls can often be circumvented with a web proxy, a VPN, or by manipulating the client-side geolocation mechanism. There was no lab for this one, I'm just noting it for reference.

## Lesson learned

> In a multi-step process, security is only as strong as the weakest link in the chain; if the check is missing on one step, send that step's request directly. And tying authorization to a part of the request the attacker can set (the `Referer` header, the location) isn't safe, because that part is decided by the attacker, not by you.
