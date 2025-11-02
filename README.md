# 💸 Secure P2P Payment Simulator

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![Streamlit](https://img.shields.io/badge/Framework-Streamlit-red)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Active-success)

---

## 🧾 Assignment Information

**Assignment 2 — Cybersecurity for FinTech**  
**Course:** Cybersecurity for Financial Technology  
**Instructor:** *Sir Usama Janjua*  
**Student Project:** Secure P2P Payment Simulator  

---

## 🧭 Overview

This project is a **secure FinTech web application** that demonstrates multiple **cybersecurity principles** — including **authentication**, **encryption**, **input validation**, **data protection**, and **audit logging** — using **Python** and **Streamlit**.

It acts as a **peer-to-peer (P2P) payment simulator**, allowing users to register, log in, transfer money, and view transaction history — all while applying strong **security and error-handling techniques**.

This application is designed **for educational and testing purposes** under the course *Cybersecurity for FinTech*.

---

## ⚙️ Tech Stack

| Layer | Technology |
|-------|-------------|
| **Frontend** | [Streamlit](https://streamlit.io) |
| **Backend** | Python |
| **Database** | SQLite |
| **Encryption / Hashing** | bcrypt (passwords), Fernet (balances) |
| **Logging** | Python Logging module |
| **Error Handling** | Secure exception handling and input validation |

---

## 🔐 Security Features

| Feature | Description | Purpose |
|----------|--------------|----------|
| **User Registration & Login** | Stores hashed passwords securely using bcrypt | Authentication & password testing |
| **Password Validation** | Enforces strong password rules (minimum 8 characters, mixed types) | Password strength testing |
| **Input Validation** | Filters and blocks malicious input like `<script>` | Injection & XSS testing |
| **Session Management** | Handles login sessions and logout securely | Unauthorized access testing |
| **Encrypted Data Storage** | Encrypts balance information using AES-based Fernet | Data confidentiality testing |
| **Error Handling** | Prevents display of sensitive information in errors | Information leakage testing |
| **Encryption / Decryption Option** | Uses Fernet for data encryption/decryption demo | Data protection testing |
| **Audit / Activity Logs** | Logs all critical actions securely | Integrity & traceability testing |
| **Profile Update Page** | Allows profile editing with input validation | Access control testing |
| **File Upload Validation (Optional)** | Restricts file types & validates uploads | File-based attack testing |

---

## 🧱 Project Structure

