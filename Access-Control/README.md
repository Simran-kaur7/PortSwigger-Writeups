<div align="center">

# 🔐 PortSwigger: Access Control

**13 labs, 13 solved. Every one of them was somebody forgetting to check who's asking.**

![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Web%20Security%20Academy-orange?style=flat-square)
![Category](https://img.shields.io/badge/Category-Access%20Control-blue?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice%20%E2%86%92%20Practitioner-yellow?style=flat-square)
![Labs](https://img.shields.io/badge/Labs%20Solved-13%2F13-brightgreen?style=flat-square)

</div>

---

## So what's this about

Access control is the part of an app that decides who is allowed to do what. When it breaks, a normal user ends up in the admin panel (**vertical** escalation) or reads someone else's data (**horizontal** escalation). These 13 labs from the PortSwigger Web Security Academy walk through the ways that happens: hidden admin URLs, forgeable cookies, mass assignment, IDOR, and checks that trust headers, methods or a single step of a flow.

## What I used

- Browser DevTools (cookies, page source)
- Burp Suite: Proxy and Repeater
- The lab credentials PortSwigger provides (`wiener:peter`, `administrator:admin`)

## Labs at a glance

| # | Lab | Level | Vulnerability | Jump to |
|---|-----|-------|---------------|---------|
| 1 | Unprotected admin functionality | 🟢 Apprentice | Vertical privilege escalation (CWE-306) | [Read ↓](#lab-1-unprotected-admin-functionality) |
| 2 | Unprotected admin functionality with unpredictable URL | 🟢 Apprentice | Security through obscurity (CWE-306) | [Read ↓](#lab-2-unprotected-admin-functionality-with-unpredictable-url) |
| 3 | User role controlled by request parameter | 🟢 Apprentice | Vertical privilege escalation (forgeable cookie) (CWE-565) | [Read ↓](#lab-3-user-role-controlled-by-request-parameter) |
| 4 | User role can be modified in user profile | 🟢 Apprentice | Mass assignment / vertical privilege escalation (CWE-915) | [Read ↓](#lab-4-user-role-can-be-modified-in-user-profile) |
| 5 | URL-based access control can be circumvented | 🟡 Practitioner | Front-end restriction bypass (X-Original-URL) (CWE-285) | [Read ↓](#lab-5-urlbased-access-control-can-be-circumvented) |
| 6 | Method-based access control can be circumvented | 🟡 Practitioner | HTTP method tampering (CWE-285) | [Read ↓](#lab-6-methodbased-access-control-can-be-circumvented) |
| 7 | User ID controlled by request parameter | 🟢 Apprentice | Horizontal privilege escalation (IDOR) (CWE-639) | [Read ↓](#lab-7-user-id-controlled-by-request-parameter) |
| 8 | User ID controlled by request parameter, with unpredictable user IDs | 🟢 Apprentice | Horizontal privilege escalation (IDOR with GUIDs) (CWE-639) | [Read ↓](#lab-8-user-id-controlled-by-request-parameter-with-unpredictable-user-ids) |
| 9 | User ID controlled by request parameter with data leakage in redirect | 🟢 Apprentice | Sensitive data in redirect response (CWE-200) | [Read ↓](#lab-9-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect) |
| 10 | User ID controlled by request parameter with password disclosure | 🟡 Practitioner | Horizontal-to-vertical privilege escalation (CWE-200) | [Read ↓](#lab-10-user-id-controlled-by-request-parameter-with-password-disclosure) |
| 11 | Insecure direct object references | 🟢 Apprentice | IDOR (static file references) (CWE-639) | [Read ↓](#lab-11-insecure-direct-object-references) |
| 12 | Multi-step process with no access control on one step | 🟡 Practitioner | Broken multi-step authorization (CWE-862) | [Read ↓](#lab-12-multistep-process-with-no-access-control-on-one-step) |
| 13 | Referer-based access control | 🟡 Practitioner | Header-based authorization bypass (CWE-293) | [Read ↓](#lab-13-refererbased-access-control) |

---

## How it went down

### Lab 1: Unprotected admin functionality
<a id="lab-1-unprotected-admin-functionality"></a>

🟢 Apprentice · Vertical privilege escalation · CWE-306

**Goal:** Delete the user carlos through an admin panel that has no access control.

1. Open `/robots.txt` and spot the `Disallow: /administrator-panel` entry.
2. Browse to `/administrator-panel`. No login is required.
3. Delete the user `carlos`. Lab solved.
   <img src="images/lab01-step3.png" alt="Lab 1, step 3" width="700">


```http
GET /robots.txt
Disallow: /administrator-panel
```

> **Takeaway:** robots.txt tells attackers exactly where to look. Hiding a path is not access control.

---

### Lab 2: Unprotected admin functionality with unpredictable URL
<a id="lab-2-unprotected-admin-functionality-with-unpredictable-url"></a>

🟢 Apprentice · Security through obscurity · CWE-306

**Goal:** Find the hidden admin panel and delete carlos.

1. Open the My account / login page.
2. View the page source and read the inline JavaScript.
3. Find the hidden admin route referenced in the script: `/admin-vr70w2`.
   <img src="images/lab02-step3.png" alt="Lab 2, step 3" width="700">

4. Browse to that path, get admin access, and delete `carlos`. Lab solved.
   <img src="images/lab02-step4.png" alt="Lab 2, step 4" width="700">


> **Takeaway:** An unguessable URL that leaks through client-side code is still unprotected. The server must check authorization itself.

---

### Lab 3: User role controlled by request parameter
<a id="lab-3-user-role-controlled-by-request-parameter"></a>

🟢 Apprentice · Vertical privilege escalation (forgeable cookie) · CWE-565

**Goal:** Use the forgeable cookie to reach `/admin` and delete carlos. Credentials: `wiener:peter`.

1. Log in as `wiener:peter`.
2. Open DevTools > Application > Cookies and find `Admin=false`.
   <img src="images/lab03-step2.png" alt="Lab 3, step 2" width="700">

3. Change the value to `true` and reload the page.
   <img src="images/lab03-step3-1.png" alt="Lab 3, step 3" width="700">

   <img src="images/lab03-step3-2.png" alt="Lab 3, step 3" width="700">

4. Open the admin panel and delete `carlos`. Lab solved.
   <img src="images/lab03-step4.png" alt="Lab 3, step 4" width="700">


```http
Cookie: session=...; Admin=true
```

> **Takeaway:** Never store the user's privilege level in something the user controls. Keep roles server-side.

---

### Lab 4: User role can be modified in user profile
<a id="lab-4-user-role-can-be-modified-in-user-profile"></a>

🟢 Apprentice · Mass assignment / vertical privilege escalation · CWE-915

**Goal:** The admin panel needs `roleid: 2`. Promote wiener and delete carlos. Credentials: `wiener:peter`.

1. Log in as `wiener:peter`.
2. Submit the change-email form, intercept it in Burp, and send it to Repeater.
3. Notice the JSON response also returns `username`, `email`, `apikey` and `roleid`.
4. Add `"roleid": 2` to the JSON body and resend. The response now shows `roleid: 2`.
   <img src="images/lab04-step4.png" alt="Lab 4, step 4" width="700">

5. Open `/admin` and delete `carlos`. Lab solved.
   <img src="images/lab04-step5.png" alt="Lab 4, step 5" width="700">


```http
POST /my-account/change-email

{"email":"test@test.com","roleid":2}
```

> **Takeaway:** The server binds client-supplied fields straight onto the user object. Only accept an allow-list of fields.

---

### Lab 5: URL-based access control can be circumvented
<a id="lab-5-urlbased-access-control-can-be-circumvented"></a>

🟡 Practitioner · Front-end restriction bypass (X-Original-URL) · CWE-285

**Goal:** A front-end system blocks `/admin`, but the back-end honours the `X-Original-URL` header. Delete carlos.

1. Request `/admin` and see it blocked. Send the request to Repeater.
2. Change the request line to `GET /` and add `X-Original-URL: /invalid`. The response is "Not Found", which confirms the back-end reads the header.
   <img src="images/lab05-step2.png" alt="Lab 5, step 2" width="700">

3. Change the header to `X-Original-URL: /admin`. The admin panel is returned.
   <img src="images/lab05-step3.png" alt="Lab 5, step 3" width="700">

4. Change it to `X-Original-URL: /admin/delete`. The response says "missing parameter 'username'".
   <img src="images/lab05-step4.png" alt="Lab 5, step 4" width="700">

5. Add `?username=carlos` to the request line and send. Lab solved.
   <img src="images/lab05-step5-1.png" alt="Lab 5, step 5" width="700">

   <img src="images/lab05-step5-2.png" alt="Lab 5, step 5" width="700">


```http
GET /?username=carlos HTTP/2
X-Original-URL: /admin/delete
```

> **Takeaway:** Access checks that live only in a front-end proxy collapse when the back-end trusts override headers. Enforce authorization in the application.

---

### Lab 6: Method-based access control can be circumvented
<a id="lab-6-methodbased-access-control-can-be-circumvented"></a>

🟡 Practitioner · HTTP method tampering · CWE-285

**Goal:** Log in as wiener and promote yourself to admin. Admin credentials for exploring: `administrator:admin`.

1. Log in as `administrator:admin`, open the admin panel, and send the "upgrade carlos" request to Repeater.
2. In a private window, log in as `wiener:peter` and copy that session cookie.
3. Swap wiener's session cookie into the Repeater request. The response is "Unauthorized".
   <img src="images/lab06-step3.png" alt="Lab 6, step 3" width="700">

4. Change the method from `POST` to `POSTX`. The error changes to "missing parameter 'username'", so the method is not being checked consistently.
   <img src="images/lab06-step4.png" alt="Lab 6, step 4" width="700">

5. Change the method to `GET` (right-click > Change request method), set `username=wiener`, and send. wiener is now an admin. Lab solved.
   <img src="images/lab06-step5-1.png" alt="Lab 6, step 5" width="700">

   <img src="images/lab06-step5-2.png" alt="Lab 6, step 5" width="700">

   <img src="images/lab06-step5-3.png" alt="Lab 6, step 5" width="700">


```http
GET /admin-roles?username=wiener&action=upgrade
Cookie: session=<wiener's session>
```

> **Takeaway:** Restricting only one HTTP method leaves the others open. Apply the access rule to the action, whatever the method.

---

### Lab 7: User ID controlled by request parameter
<a id="lab-7-user-id-controlled-by-request-parameter"></a>

🟢 Apprentice · Horizontal privilege escalation (IDOR) · CWE-639

**Goal:** Get carlos's API key. Credentials: `wiener:peter`.

1. Log in as `wiener:peter` and open My account.
2. Change the URL parameter to `id=carlos`.
   <img src="images/lab07-step2.png" alt="Lab 7, step 2" width="700">

3. Read carlos's API key from the page and submit it. Lab solved.
   <img src="images/lab07-step3.png" alt="Lab 7, step 3" width="700">


```http
GET /my-account?id=carlos
```

> **Takeaway:** Never trust an ID from the request to decide whose data to return. Tie it to the authenticated session.

---

### Lab 8: User ID controlled by request parameter, with unpredictable user IDs
<a id="lab-8-user-id-controlled-by-request-parameter-with-unpredictable-user-ids"></a>

🟢 Apprentice · Horizontal privilege escalation (IDOR with GUIDs) · CWE-639

**Goal:** Find carlos's GUID and use it to get his API key. Credentials: `wiener:peter`.

1. Log in as `wiener:peter`.
2. Browse the blog posts on the home page and find one written by `carlos`.
   <img src="images/lab08-step2.png" alt="Lab 8, step 2" width="700">

3. Click the author link. carlos's user ID appears in the URL.
   <img src="images/lab08-step3.png" alt="Lab 8, step 3" width="700">

4. Copy the GUID, go to My account, and replace the `id` parameter with it.
5. Read carlos's API key and submit it. Lab solved.
   <img src="images/lab08-step5.png" alt="Lab 8, step 5" width="700">


> **Takeaway:** GUIDs make IDs hard to guess, not hard to find. If they leak elsewhere in the app, the missing check is exposed again.

---

### Lab 9: User ID controlled by request parameter with data leakage in redirect
<a id="lab-9-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect"></a>

🟢 Apprentice · Sensitive data in redirect response · CWE-200

**Goal:** Get carlos's API key. Credentials: `wiener:peter`.

1. Log in as `wiener:peter`.
2. Intercept the My account request in Burp and send it to Repeater.
3. Change the parameter to `id=carlos` and send.
   <img src="images/lab09-step3.png" alt="Lab 9, step 3" width="700">

4. The server answers with a redirect to the login page, but the redirect response body still contains carlos's API key.
   <img src="images/lab09-step4.png" alt="Lab 9, step 4" width="700">

5. Copy the key and submit it. Lab solved.
   <img src="images/lab09-step5.png" alt="Lab 9, step 5" width="700">


> **Takeaway:** A redirect does not stop the body from being read. Do not render sensitive data before the access check has passed.

---

### Lab 10: User ID controlled by request parameter with password disclosure
<a id="lab-10-user-id-controlled-by-request-parameter-with-password-disclosure"></a>

🟡 Practitioner · Horizontal-to-vertical privilege escalation · CWE-200

**Goal:** Retrieve the administrator's password, then delete carlos. Credentials: `wiener:peter`.

1. Log in as `wiener:peter`.
2. Intercept the My account request and send it to Repeater.
3. Change the parameter to `id=administrator` and send.
4. The administrator's password is pre-filled in the masked password input and is visible in the response HTML.
   <img src="images/lab10-step4.png" alt="Lab 10, step 4" width="700">

5. Log in as `administrator` with that password, open the admin panel, and delete `carlos`. Lab solved.
   <img src="images/lab10-step5.png" alt="Lab 10, step 5" width="700">


```http
GET /my-account?id=administrator
```

> **Takeaway:** A masked input only hides a value on screen. Never send a user's password back to the client, and chain IDOR with data exposure for full takeover.

---

### Lab 11: Insecure direct object references
<a id="lab-11-insecure-direct-object-references"></a>

🟢 Apprentice · IDOR (static file references) · CWE-639

**Goal:** Find carlos's password in the stored chat transcripts and log in as him.

1. Open the Live chat page, send a message, and click View transcript.
2. Notice the transcript downloads as a numbered file, `2.txt`, then `3.txt` on the next one.
3. Intercept the request and send it to Repeater. Change the file to `/download-transcript/1.txt`.
   <img src="images/lab11-step3-1.png" alt="Lab 11, step 3" width="700">

   <img src="images/lab11-step3-2.png" alt="Lab 11, step 3" width="700">

4. Open the response and read `1.txt`. It contains carlos's password.
   <img src="images/lab11-step4-1.png" alt="Lab 11, step 4" width="700">

   <img src="images/lab11-step4-2.png" alt="Lab 11, step 4" width="700">

5. Log in as `carlos` with the stolen password. Lab solved.
   <img src="images/lab11-step5.png" alt="Lab 11, step 5" width="700">


```http
GET /download-transcript/1.txt
```

> **Takeaway:** Sequential, static file names are guessable. Check who is allowed to read each object, not just that the object exists.

---

### Lab 12: Multi-step process with no access control on one step
<a id="lab-12-multistep-process-with-no-access-control-on-one-step"></a>

🟡 Practitioner · Broken multi-step authorization · CWE-862

**Goal:** Promote wiener to admin. Admin credentials for exploring: `administrator:admin`.

1. Log in as `administrator:admin`, open the admin panel, and start the "upgrade carlos" action.
2. The app asks for a confirmation step. Click Yes and send the confirmation request to Repeater.
   <img src="images/lab12-step2.png" alt="Lab 12, step 2" width="700">

3. Replace the session cookie with wiener's session. The response is the same, so this step does not check who is asking.
   <img src="images/lab12-step3.png" alt="Lab 12, step 3" width="700">

4. Change `username` to `wiener` and send. wiener gets admin access. Lab solved.
   <img src="images/lab12-step4.png" alt="Lab 12, step 4" width="700">


```http
POST /admin-roles
Cookie: session=<wiener's session>

action=upgrade&confirmed=true&username=wiener
```

> **Takeaway:** Every step of a multi-step flow needs its own authorization check. Securing the first step is not enough.

---

### Lab 13: Referer-based access control
<a id="lab-13-refererbased-access-control"></a>

🟡 Practitioner · Header-based authorization bypass · CWE-293

**Goal:** Promote wiener to admin. Admin credentials for exploring: `administrator:admin`.

1. Log in as `administrator:admin`, open the admin panel, and send the "upgrade carlos" request to Repeater.
2. Note that the request carries a `Referer` header pointing at the admin page. The app uses it to decide whether you came from the admin panel.
   <img src="images/lab13-step2.png" alt="Lab 13, step 2" width="700">

3. Replace the session cookie with wiener's session. The response is unchanged, because the Referer is still accepted.
   <img src="images/lab13-step3.png" alt="Lab 13, step 3" width="700">

4. Change `username` to `wiener` and resend. wiener gets admin access. Lab solved.
   <img src="images/lab13-step4-1.png" alt="Lab 13, step 4" width="700">

   <img src="images/lab13-step4-2.png" alt="Lab 13, step 4" width="700">


```http
GET /admin-roles?username=wiener&action=upgrade
Referer: https://<lab-id>.web-security-academy.net/admin
Cookie: session=<wiener's session>
```

> **Takeaway:** The Referer header is entirely client-controlled. It can never prove where a request came from or who is allowed to make it.

---

## What I actually learned

- **Hiding is not protecting.** robots.txt entries, secret URLs and GUIDs only slow someone down. The server has to check authorization on every request.
- **Anything the client controls can be forged.** Cookies, JSON fields, the `Referer` header and `X-Original-URL` all fall into this group.
- **Check every step and every method.** A secure first step, or a rule on just `POST`, leaves the rest of the flow open.
- **Tie data to the session, not to a parameter.** An `id` in the URL should never decide whose data comes back.
- **Small leaks chain together.** A leaked GUID, a redirect body or a pre-filled password field turned a single IDOR into full account takeover.

## About credentials and answers

The accounts used here (`wiener:peter`, `administrator:admin`) are the public lab credentials PortSwigger gives to everyone. The screenshots show lab-instance values such as session cookies, API keys and passwords. Those belong to short-lived lab instances that PortSwigger generates fresh for every attempt, so they are throwaway and I left them as they were. These writeups are for the Academy's own lab environments only.

---

<div align="center">

Writeup by **Simranjit Kaur** · [← Back to all writeups](../README.md)

</div>
