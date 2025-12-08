This project provides secure user authentication using JWT (JSON Web Token).
It allows users to register, log in, and then access protected APIs only when they provide a valid token.
This makes your backend secure in real-world applications like dashboards, banking apps, ERP systems, mobile apps, etc.

**Register → Login → Get Token → Use Token to access secure APIs**

🔐 Workflow Summary (Easy to Understand)
1. User Registration
User sends username & password to /auth/register
Password is encrypted and stored in the database
New account is created
No token at this stage, just registration

2. User Login (Token Generation)
User sends login credentials to /auth/login
Server verifies username & password
If valid → JWT Token is generated and returned
Token is proof of authentication
This token acts like a digital access card


3. Access Protected Endpoints
User sends request to protected APIs
Must include token in the request header:
Authorization: Bearer <token>
Server validates token
If token is valid → access granted
If token missing/invalid → access denied (401 Unauthorized)

//Full Internal Flow
REGISTER → Save user in DB (with encrypted password)
LOGIN → Verify user → Generate token → Return token to client
REQUEST PROTECTED API → Must send token
FILTER → Validate token → Load user → Allow request
NO TOKEN → Access Denied!

