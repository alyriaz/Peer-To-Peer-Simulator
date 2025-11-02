# 🔐 Secure FinTech P2P Payment Simulator

**CY4053 - Cybersecurity for FinTech**  
**Assignment 2: Secure FinTech App Development & Manual Cybersecurity Testing**  
**BSFT - 7th Semester (Fall 2025)**

---

## 📋 Project Overview

This is a secure peer-to-peer (P2P) payment simulator built with **Streamlit** and **SQLite**, demonstrating critical cybersecurity concepts including authentication, encryption, input validation, session management, and secure data handling. The application implements industry-standard security practices suitable for FinTech applications.

---

## ✨ Features

### 🔑 Security Features Implemented

| Feature | Description | Security Benefit |
|---------|-------------|------------------|
| **User Authentication** | Bcrypt password hashing with salt | Protects against rainbow table attacks |
| **Strong Password Policy** | Enforces uppercase, lowercase, digits, symbols, min 8 chars | Prevents weak password usage |
| **Data Encryption** | Fernet symmetric encryption for sensitive data | Protects data at rest |
| **Input Validation** | Validates all user inputs with type checking | Prevents injection attacks |
| **Session Management** | Streamlit session state with logout functionality | Controls unauthorized access |
| **Activity Logging** | Comprehensive audit trail in `activity.log` | Enables security monitoring |
| **Error Handling** | Generic error messages without stack traces | Prevents information leakage |
| **File Upload Validation** | Type and size restrictions on uploads | Mitigates file-based attacks |
| **Secure Storage** | Encrypted balance storage in database | Data confidentiality |
| **Transaction Integrity** | Immutable transaction records with timestamps | Audit trail and non-repudiation |

### 💡 Application Features

- **User Registration & Login**: Secure account creation with password validation
- **P2P Payments**: Send money between users with balance verification
- **Transaction History**: View complete payment history
- **Profile Management**: Update password with validation
- **Encryption Tool**: Encrypt/decrypt text data using Fernet
- **Audit Logs**: Monitor system activity
- **File Upload**: Secure file handling with restrictions

---

## 🛠️ Technology Stack

- **Language**: Python 3.8+
- **Web Framework**: Streamlit
- **Database**: SQLite3
- **Password Hashing**: Bcrypt
- **Encryption**: Cryptography (Fernet)
- **Logging**: Python logging module

---

## 📦 Installation & Setup

### Prerequisites

- Python 3.8 or higher
- pip package manager

### Step 1: Clone the Repository

```bash
git clone <your-github-repo-url>
cd secure-fintech-app
```

### Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

**Required packages:**
```
streamlit
bcrypt
cryptography
```

### Step 3: Run the Application

```bash
streamlit run app.py
```

The application will open in your default browser at `http://localhost:8501`

---

## 🎯 Usage Guide

### First Time Setup

1. **Register an Account**
   - Navigate to "Register" from the sidebar
   - Choose a username
   - Create a strong password (8+ chars, uppercase, lowercase, digit, symbol)
   - Confirm password

2. **Login**
   - Navigate to "Login"
   - Enter credentials
   - Access dashboard upon successful authentication

### Using the Application

- **Send Payment**: Transfer money to other registered users
- **View Transactions**: Check your payment history
- **Update Profile**: Change password securely
- **Encrypt/Decrypt**: Test encryption functionality
- **Audit Logs**: Review system activity logs
- **Upload Files**: Test secure file upload (max 1MB, restricted types)

---

## 🔬 Manual Security Testing

This application has been manually tested with **20+ security test cases** covering:

### Test Categories

1. **Authentication Testing**
   - Password strength validation
   - Login credential verification
   - Duplicate user prevention

2. **Input Validation Testing**
   - SQL injection attempts
   - XSS prevention
   - Special character handling
   - Input length limits
   - Type validation (numeric fields)

3. **Session Management Testing**
   - Unauthorized access attempts
   - Logout functionality
   - Session state persistence

4. **Data Protection Testing**
   - Password hashing verification
   - Balance encryption
   - Sensitive data storage

5. **Error Handling Testing**
   - Generic error messages
   - No stack trace exposure
   - Graceful failure handling

6. **File Upload Testing**
   - File type restrictions
   - File size limits

7. **Transaction Security**
   - Insufficient funds handling
   - Self-transfer prevention
   - Transaction integrity

### Test Documentation

Complete test cases with screenshots are documented in `Test_Cases.xlsx` including:
- Test case number and description
- Actions performed
- Expected vs observed outcomes
- Pass/Fail status
- Supporting screenshots

---

## 📂 Project Structure

```
secure-fintech-app/
│
├── app.py                  # Main application file
├── database.db             # SQLite database (generated)
├── secret.key              # Encryption key (generated, gitignored)
├── activity.log            # Audit log (generated)
├── requirements.txt        # Python dependencies
├── README.md               # This file
├── Test_Cases.xlsx         # Manual testing documentation
└── screenshots/            # Test case screenshots
```

---

## 🔒 Security Best Practices Implemented

1. **Password Security**
   - Bcrypt with automatic salt generation
   - Strong password policy enforcement
   - No plaintext password storage

2. **Data Encryption**
   - Fernet symmetric encryption for sensitive data
   - Secure key management (600 permissions)
   - Encrypted balance storage

3. **Input Sanitization**
   - Parameterized SQL queries
   - Type validation on all inputs
   - Length restrictions

4. **Secure Session Management**
   - Session state tracking
   - Clean logout mechanism
   - No persistent sessions without login

5. **Audit Trail**
   - Timestamped activity logs
   - User action tracking
   - Security event logging

6. **Error Handling**
   - Generic error messages to users
   - Detailed logging for administrators
   - No sensitive information exposure

---

## 🚨 Known Limitations

- **Local Storage Only**: Data stored locally, not production-ready
- **Single User Sessions**: No concurrent user session management
- **Basic File Upload**: Limited file processing capabilities
- **No Rate Limiting**: Login attempts not rate-limited in current version
- **No Email Verification**: Registration doesn't require email confirmation

---

## 📊 Database Schema

### Users Table
```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT UNIQUE NOT NULL,
    password BLOB NOT NULL,
    balance TEXT NOT NULL  -- Encrypted
)
```

### Transactions Table
```sql
CREATE TABLE transactions (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    sender TEXT NOT NULL,
    receiver TEXT NOT NULL,
    amount REAL NOT NULL,
    timestamp TEXT NOT NULL
)
```

---

## 🧪 Testing Recommendations

### Additional Manual Tests

- **Brute Force Testing**: Multiple failed login attempts
- **Session Hijacking**: Attempt to access authenticated pages
- **CSRF Testing**: Cross-site request forgery attempts
- **Race Conditions**: Simultaneous transaction attempts
- **Data Tampering**: Direct database modification attempts

### Automated Testing (Future Work)

- Unit tests for validation functions
- Integration tests for payment flow
- Security scanning with OWASP ZAP
- Dependency vulnerability scanning

---

## 📝 Assignment Compliance

This project fulfills all requirements of CY4053 Assignment 2:

✅ **Secure App Development**
- User registration & login with hashed passwords
- Password validation rules
- Input forms with validation
- Session management
- Encrypted data storage
- Error handling
- Encryption/decryption functionality
- Audit/activity logs
- Profile update page
- File upload validation

✅ **Manual Testing**
- 20+ manual security tests documented
- Test cases with screenshots
- Pass/Fail results recorded
- Comprehensive security coverage

---

## 👨‍💻 Author

**Ali Riaz**  
**Roll Number**: 22i-9826
**BSFT - 7th Semester**  
**Course**: CY4053 - Cybersecurity for FinTech  
**Instructor**: Dr. Usama Arshad

---

## 📄 License

This project is created for educational purposes as part of CY4053 coursework.

---

## 🙏 Acknowledgments

- Dr. Usama Arshad for course instruction
- Streamlit documentation and community
- Python cryptography library maintainers
- OWASP guidelines for secure coding practices

---

**Last Updated**: November 2, 2025
