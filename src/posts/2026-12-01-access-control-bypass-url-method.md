---
no: 4
title: "Access Control Bypass: URL and Method Based"
summary: "Two labs where the security check lives in the platform layer in front of the app, not in the app's own code. In both, we slip past that layer and reach the real action on the back-end."
series: Access Control
part: 2
date: 2026-12-01 12:06:00
tags: [access control, portswigger, privilege escalation, burp]
---

In these two labs the security wasn't enforced by the application's own code, but by a layer sitting in front of it (the platform or front-end). In both, what I did was the same: get past that layer and run the actual action on the back-end.

## Lab 1 — [URL-based access control can be circumvented](https://portswigger.net/web-security/access-control/lab-url-based-access-control-can-be-circumvented)

In some systems the only thing guarding the door is a doorman. The rule looks something like: "if a `POST` comes to `/admin/delete`, reject it." The catch is this: even if the firewall blocks the URL, the back-end can still read certain special headers in the request and carry out the action anyway. This is called a platform misconfiguration.

So we show the firewall a harmless, allowed path, and whisper where we actually want to go through a header:

```http
GET /?username=carlos HTTP/2
Host: target-site.com
Cookie: session=...
X-Original-URL: /admin/delete
```

The firewall sees `GET /` and lets the request through, while the back-end looks at `X-Original-URL` and actually runs `/admin/delete`. In this lab the back-end honored that header, so I could make it read and execute whatever URL I wanted.

## Lab 2 — [Method-based access control can be circumvented](https://portswigger.net/web-security/access-control/lab-method-based-access-control-can-be-circumvented)

Here we get past the control that stops a normal user (wiener) from making themselves an admin.

First I logged in as the admin, ran "make wiener an admin," and caught the request in Burp. The goal was to see exactly which request does the privilege upgrade: `POST /admin-roles?username=wiener&action=upgrade`.

![The POST /admin-roles request captured as admin, with username=wiener and action=upgrade in the body](/images/004/method-post.png)

Then I logged out, logged back in as wiener, and grabbed wiener's cookie (the session identifier). I sent the admin request to Repeater, deleted the admin cookie inside it, and pasted wiener's cookie in its place. When I sent it, I got **401 Unauthorized**, because the rule said "only admins can POST to `/admin-roles`."

Here's the bypass: I deleted the `POST` on the request's first line and made it `GET`. This time the request went through (200 OK), and wiener made themselves an admin.

![The same request succeeds when sent with the GET method](/images/004/method-get.png)

The idea here: an HTTP method is really just a label. The developer put the access check only on `POST`, but the back-end code doesn't look at the method at all; it acts purely on the parameters (`username`, `action`). Change the method to `GET` and the check never fires, while the code keeps doing its job. By the way, the reason I swapped in wiener's cookie is this: if I'd continued with the admin's cookie, the system would just say "of course you can, you're the admin," and I wouldn't have tested anything. I wanted to see whether a normal user could pull this off.

## Lesson learned

> First ask: is the access check done in the application itself, or in the platform/front-end layer in front of it? If it's in the front layer, you can reach the back-end by changing a header (`X-Original-URL`) or the method (`POST → GET`).
