# session-hijacking-burp-case-study
# 🔐 Session Hijacking Case Study using Burp Suite

🚨 **Accessed an account without a password — here’s how.**

---

## 📌 Overview

This project demonstrates how session hijacking vulnerabilities can be identified and exploited in a web application using Burp Suite.

The goal was to understand how improper session management can lead to unauthorized access without authentication.

---

## 🎯 Objective

* Analyze session handling in a web application
* Intercept HTTP requests
* Extract session cookies
* Replay requests to bypass authentication

---

## 🛠 Tools Used

* Burp Suite (Proxy + Repeater)
* Web Browser
* Test Environment (testphp.vulnweb.com)

---

## ⚙️ Attack Workflow

### 🔹 Step 1: Login to Application

User logs in and receives a session cookie.

---

### 🔹 Step 2: Intercept Request

Captured HTTP request using Burp Suite.

```http
Cookie: PHPSESSID=ABC123XYZ
```

---

### 🔹 Step 3: Extract Session ID

Identified session ID stored in cookies.

---

### 🔹 Step 4: Replay Attack

Reused the same session cookie using Burp Repeater.

---

### 🔹 Step 5: Unauthorized Access

Access was granted without entering credentials.

💀 **Session successfully hijacked**

---


---

## 💥 Impact

* Unauthorized account access
* Data exposure
* Financial risks
* Full account takeover

---

## 🔒 Countermeasures

* Enforce HTTPS
* Use HttpOnly & Secure cookies
* Implement session timeout
* Regenerate session IDs

---

## 🧠 Key Learning

> After login, your session ID becomes your identity.
> If stolen, authentication becomes useless.

---

## 🚀 Conclusion

This project highlights the importance of secure session management and demonstrates how attackers exploit weak implementations.

---

