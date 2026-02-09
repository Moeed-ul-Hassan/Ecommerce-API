# 🎓 E-commerce API: Learning Journal

This document tracks our discussions, your questions, and the key concepts of our project.

---

## 🌐 1. Stateless vs Stateful Systems
**Your Insight:** "Stateless system does not store this information on the server; each request is treated independently, improving scalability and reliability."

**The Concept:**
- **Stateful:** The server remembers you (like a teller at a small bank who knows your face). It stores a "session" in its memory. If that server crashes, it "forgets" you.
- **Stateless:** Each request is a complete package (like using a self-service ATM with your card). The server doesn't need to remember who you are between requests because the **JWT** tells it everything it needs to know every single time.

**Why it matters for our API:**
1. **Scalability:** We can add 100 more servers, and any of them can handle your request.
2. **Reliability:** If one server dies, you don't get logged out; the next server just reads your JWT and keeps going.

---

## 🔑 2. Authentication with JWT
**The Question:** "I don't know JWT concept."

**The Answer:** 
JWT is a **Digital ID Card**. Instead of the server keeping a file on you, it gives you a signed "wristband" (the token).
- **Structure:** `Header.Payload.Signature`
- **Security:** The server uses a `JWT_SECRET` to sign the token. If a hacker changes even one letter in your `user_id`, the signature becomes invalid.

**FAQs:**
1. **Is the data in a JWT encrypted?** No, it's only *encoded*. Anyone can read it, but no one can *change* it without the secret key.
2. **Where do we store it?** Usually in the browser's `LocalStorage` or a `Cookie`.

---

## 🔒 3. Password Security & Hashing
**The Question:** "How Go deal with it that if a user adds a custom passwords?"
**The Follow-up:** "Isn't hashing an old technique as the Hackers have developed Too much solutions to decrypt the password?"

**The Answer:** 
We use **One-Way Hashing**. It's not encryption; there is no "undo" button.
- **Salting:** We add unique random data to every password so even identical passwords (`123456`) look totally different in our database.
- **Work Factor:** We use algorithms like **Bcrypt** or **Argon2id** that are intentionally "slow." A hacker can't "decrypt" it; they have to guess, and we've made guessing take forever.

---

## 🛡️ 4. Cryptography Overview
**The Question:** "What is cryptography?"

**The Answer:** 
The science of hiding information.
1. **Hashing:** One-way (for passwords).
2. **Symmetric Encryption:** One key rocks/unlocks (for files).
3. **Asymmetric Encryption:** Two keys (Public/Private) - how the whole internet (HTTPS) stays secure.

---

## 💡 Quick Reference: My Journey
- [x] Understanding JWT Basics
- [x] Understanding Stateless Architecture
- [x] Understanding Password Hashing vs Encryption
- [ ] Next: Connecting Go to PostgreSQL
