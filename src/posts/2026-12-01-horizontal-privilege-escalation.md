---
no: 5
title: "Horizontal Privilege Escalation"
summary: "Four ways to reach another user's resources: changing the id in the URL, leaking an unpredictable GUID from somewhere, catching data that leaks during a redirect, and climbing all the way to admin through a disclosed password."
series: Access Control
part: 3
date: 2026-12-01 12:05:00
tags: [access control, portswigger, privilege escalation, idor, burp]
---

Horizontal privilege escalation means reaching another user's resources instead of just my own. We both have an "orders" page, but I shouldn't be able to go look at yours; these labs are the cases where that "shouldn't" doesn't actually hold. All four labs in this part are variations on the same idea.

## Lab 1 — [User ID controlled by request parameter](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter)

The most basic version. The resource is decided by an `id` parameter in the URL, and the server never asks "does this id actually belong to you?" I set `id=carlos`, carlos's account opened up, and his API key was right there.

![The account page opened with id=carlos, showing carlos's API key](/images/005/user-id-apikey.png)

## Lab 2 — [User ID controlled by request parameter, with unpredictable user IDs](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-unpredictable-user-ids)

Some applications use unpredictable values instead of an incrementing number, so the parameter can't be exploited so easily. A GUID is an example, something like `my-account?id=25c3b467-8048-447c-afd8-fb2635556c9d`. This makes guessing another user's id much harder.

But unpredictable doesn't mean secret. If that GUID shows up somewhere by accident, say in a message or a comment, it's game over. In this lab I clicked on carlos's blog post, and the page that opened had his userId sitting in it as a GUID. I took it, tried it in my own account URL, and reached carlos's account.

![carlos's blog post page; the GUID appears as a userId in the URL](/images/005/guid-blog.png)

My takeaway: **look everywhere.** Don't relax just because an id is unpredictable; that value might be leaking somewhere.

## Lab 3 — [User ID controlled by request parameter with data leakage in redirect](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect)

Sensible sites redirect you to the login page when you tamper with an id; you can't just instantly become carlos. But in this lab, even with the redirect, data was leaking inside the response. I sent the request, the page was bouncing me to login, but when I looked at the response body carlos's data (his API key) was right there.

![The request redirects to login, but carlos's data leaks in the response body](/images/005/data-leak.png)

So a page redirecting you elsewhere doesn't mean it never sent the real answer. The response is worth a look.

## From horizontal to vertical: [password disclosure](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-password-disclosure)

Sometimes a horizontal flaw carries you into a vertical one. If the target user is an admin, reaching their account page can mean seeing or changing the admin's password.

In this lab I logged in as wiener and changed the id in the URL to `administrator`. I got a change-password page again, but when I looked at the page source, the admin's password was sitting right there in the password field's `value`. I took the password and logged in as admin. So something that started as peeking at someone else's page ended with admin privileges.

![In the change-password form source, the admin's password appears in the password input's value](/images/005/password-disclosure.png)

Note to self: CSRF came up a lot across these labs and got me curious; I'll look into it next.

## Lesson learned

> Horizontal privilege escalation is about reaching someone else's resources. Even when the id is unpredictable (a GUID), look everywhere, because that value can leak somewhere like a blog, a message, or a response. Even when the site redirects you, data can still slip out in the response. And sometimes looking at someone else's page (like a disclosed password) carries you straight up to admin.
